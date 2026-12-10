<script>
  import { joinRoom } from "trystero";
  import { onMount } from "svelte";
  import ImagePicker from "./lib/ImagePicker.svelte";

  let pickedId = $state(null);
  let pickedItem = $state(null);
  let canvasItems = $state([]);
  let canvasTexts = $state([]);
  let draftText = $state("");

  let canvasEl;
  let docState;
  let dragState = null; // { kind: "item" | "text", uid, offsetX, offsetY, width, height }
  const imgCache = new Map();

  const url = new URL(window.location.href);
  let roomId = url.searchParams.get("id");
  if (!roomId) {
    roomId = crypto.randomUUID();
    url.searchParams.set("id", roomId);
    window.history.replaceState({}, "", url);
  }

  function loadImage(src) {
    if (imgCache.has(src)) return Promise.resolve(imgCache.get(src));
    return new Promise((resolve) => {
      const img = new Image();
      img.onload = () => {
        imgCache.set(src, img);
        resolve(img);
      };
      img.src = src;
    });
  }

  function getWrappedLines(ctx, text, maxWidth) {
    const words = text.split(/\s+/).filter(Boolean);
    const lines = [];
    let line = "";

    for (const word of words) {
      const testLine = line ? `${line} ${word}` : word;
      if (ctx.measureText(testLine).width > maxWidth && line) {
        lines.push(line);
        line = word;
      } else {
        line = testLine;
      }
    }
    if (line) lines.push(line);
    return lines;
  }

  function getTextBounds(ctx, entry) {
    const maxWidth = entry.maxWidth ?? 240;
    const lineHeight = entry.lineHeight ?? 22;
    const lines = getWrappedLines(ctx, entry.text, maxWidth);
    const height = Math.max(lineHeight, lines.length * lineHeight);
    return { width: maxWidth, height, lines, lineHeight };
  }

  function clampPosition(x, y, width, height) {
    if (!canvasEl) return { x, y };
    const maxX = Math.max(0, canvasEl.width - width);
    const maxY = Math.max(0, canvasEl.height - height);
    return {
      x: Math.min(Math.max(0, x), maxX),
      y: Math.min(Math.max(0, y), maxY),
    };
  }

  async function redrawCanvas() {
    if (!canvasEl) return;
    const ctx = canvasEl.getContext("2d");
    ctx.clearRect(0, 0, canvasEl.width, canvasEl.height);

    // 1. Draw text layer FIRST (underneath images)
    ctx.save();
    ctx.font = "16px sans-serif";
    ctx.fillStyle = "#222";
    ctx.textBaseline = "top";
    for (const t of canvasTexts) {
      const { lines, lineHeight } = getTextBounds(ctx, t);
      lines.forEach((line, idx) => {
        ctx.fillText(line, t.x, t.y + idx * lineHeight);
      });
    }
    ctx.restore();

    // 2. Draw images SECOND (on top of text)
    for (const item of canvasItems) {
      const img = await loadImage(item.src);
      ctx.drawImage(img, item.x, item.y, item.size, item.size);
    }
  }

  function syncDoc(updater) {
    docState?.set((prev) => {
      const base = prev ?? { items: [], texts: [] };
      return updater(base);
    });
  }

  function getCanvasCoords(e) {
    const rect = canvasEl.getBoundingClientRect();
    const scaleX = canvasEl.width / rect.width;
    const scaleY = canvasEl.height / rect.height;
    return {
      x: (e.clientX - rect.left) * scaleX,
      y: (e.clientY - rect.top) * scaleY,
    };
  }

  function findTopHit(px, py) {
    // Check images from top (end of array) to bottom first
    for (let i = canvasItems.length - 1; i >= 0; i--) {
      const item = canvasItems[i];
      if (
        px >= item.x &&
        px <= item.x + item.size &&
        py >= item.y &&
        py <= item.y + item.size
      ) {
        return {
          kind: "item",
          uid: item.uid,
          offsetX: px - item.x,
          offsetY: py - item.y,
          width: item.size,
          height: item.size,
        };
      }
    }

    // Then check text entries from top to bottom
    const ctx = canvasEl.getContext("2d");
    ctx.save();
    ctx.font = "16px sans-serif";
    for (let i = canvasTexts.length - 1; i >= 0; i--) {
      const t = canvasTexts[i];
      const { width, height } = getTextBounds(ctx, t);
      if (
        px >= t.x &&
        px <= t.x + width &&
        py >= t.y &&
        py <= t.y + height
      ) {
        ctx.restore();
        return {
          kind: "text",
          uid: t.uid,
          offsetX: px - t.x,
          offsetY: py - t.y,
          width,
          height,
        };
      }
    }
    ctx.restore();

    return null;
  }

  function handlePointerDown(e) {
    if (!canvasEl) return;
    const { x, y } = getCanvasCoords(e);
    const hit = findTopHit(x, y);
    if (!hit) return;

    canvasEl.setPointerCapture(e.pointerId);
    dragState = hit;
  }

  function handlePointerMove(e) {
    if (!dragState || !canvasEl) return;
    const { x, y } = getCanvasCoords(e);
    const clamped = clampPosition(
      x - dragState.offsetX,
      y - dragState.offsetY,
      dragState.width,
      dragState.height,
    );

    if (dragState.kind === "item") {
      canvasItems = canvasItems.map((item) =>
        item.uid === dragState.uid ? { ...item, ...clamped } : item,
      );
    } else {
      canvasTexts = canvasTexts.map((t) =>
        t.uid === dragState.uid ? { ...t, ...clamped } : t,
      );
    }

    redrawCanvas();
  }

  function handlePointerUp(e) {
    if (!dragState || !canvasEl) return;
    if (canvasEl.hasPointerCapture(e.pointerId)) {
      canvasEl.releasePointerCapture(e.pointerId);
    }

    const kind = dragState.kind;
    dragState = null;

    if (kind === "item") {
      const snapshot = canvasItems;
      syncDoc((prev) => ({ ...prev, items: snapshot }));
    } else {
      const snapshot = canvasTexts;
      syncDoc((prev) => ({ ...prev, texts: snapshot }));
    }
  }

  function addTextToCanvas(e) {
    e.preventDefault();
    const trimmed = draftText.trim();
    if (!trimmed || !canvasEl) return;

    const maxWidth = 240;
    const lineHeight = 22;
    const pos = clampPosition(
      24 + ((canvasTexts.length * 18) % 120),
      24 + ((canvasTexts.length * 24) % 140),
      maxWidth,
      lineHeight * 2,
    );

    const nextText = {
      uid: crypto.randomUUID(),
      text: trimmed,
      x: pos.x,
      y: pos.y,
      maxWidth,
      lineHeight,
    };

    canvasTexts = [...canvasTexts, nextText];
    draftText = "";
    redrawCanvas();

    syncDoc((prev) => ({
      ...prev,
      texts: [...(prev.texts ?? []), nextText],
    }));
  }

  function handleDrop(e) {
    e.preventDefault();
    if (!pickedItem || !canvasEl) return;

    const { x: rawX, y: rawY } = getCanvasCoords(e);
    const size = 64;
    const clamped = clampPosition(rawX - size / 2, rawY - size / 2, size, size);

    const nextItem = {
      uid: crypto.randomUUID(),
      src: pickedItem.src,
      x: clamped.x,
      y: clamped.y,
      size,
    };

    canvasItems = [...canvasItems, nextItem];
    redrawCanvas();
    syncDoc((prev) => ({
      ...prev,
      items: [...(prev.items ?? []), nextItem],
    }));
  }

  onMount(() => {
    let room;

    (async () => {
      try {
        room = joinRoom(
          {
            appId: "greninja.lmaoo.greninja",
            ...(import.meta.env.DEV ? { identity: "none" } : {}),
          },
          roomId,
        );
        room.onError((err) => console.error(err.code, err.message));
        room.onUserJoin(({ userId }) => console.log(userId, "joined"));
        room.onUserLeave(({ userId }) => console.log(userId, "left"));

        const { userId, peerId } = await room.getSelf();
        console.log(`user ${userId} on tab ${peerId}`);

        docState = room.makeState("doc", {
          items: [],
          texts: [],
        });

        docState.onChange((next) => {
          if (dragState) return; // avoid snapping back mid-drag
          if (Array.isArray(next?.items)) {
            canvasItems = next.items;
          }
          if (Array.isArray(next?.texts)) {
            canvasTexts = next.texts;
          }
          redrawCanvas();
        });
      } catch (err) {
        console.error("Failed to initialize room:", err);
      }
    })();

    return () => {
      room?.leave();
    };
  });
</script>

<ImagePicker
  bind:selectedId={pickedId}
  onSelect={(item) => {
    pickedItem = item;
  }}
/>

<form class="text-bar" onsubmit={addTextToCanvas}>
  <input
    type="text"
    bind:value={draftText}
    placeholder="Write a note for the page..."
  />
  <button type="submit">Add text</button>
</form>

<canvas
  bind:this={canvasEl}
  width="600"
  height="400"
  ondragover={(e) => e.preventDefault()}
  ondrop={handleDrop}
  onpointerdown={handlePointerDown}
  onpointermove={handlePointerMove}
  onpointerup={handlePointerUp}
  onpointercancel={handlePointerUp}
></canvas>

<style>
  .text-bar {
    display: flex;
    gap: 0.5rem;
    margin-top: 0.75rem;
  }

  canvas {
    display: block;
    margin-top: 0.75rem;
    border: 1px solid #888;
    touch-action: none;
  }
</style>