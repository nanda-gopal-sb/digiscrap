<script>
  import { joinRoom } from "trystero";
  import { onMount } from "svelte";
  import ImagePicker from "./lib/ImagePicker.svelte";
  import { compressImageFile } from "./lib/imageCompress.js";

  let pickedId = $state(null);
  let pickedItem = $state(null);
  let canvasItems = $state([]);
  let canvasTexts = $state([]);
  let draftText = $state("");
  let uploadX = $state(40);
  let uploadY = $state(40);
  let uploadSize = $state(80);
  let uploading = $state(false);

  let canvasEl;
  let docState;
  let sendItemAction;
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

  function upsertCanvasItem(newItem, { broadcast = false } = {}) {
    const exists = canvasItems.some((i) => i.uid === newItem.uid);
    canvasItems = exists
      ? canvasItems.map((i) => (i.uid === newItem.uid ? newItem : i))
      : [...canvasItems, newItem];

    redrawCanvas();

    if (broadcast && sendItemAction) {
      sendItemAction(newItem).catch((err) =>
        console.warn("Failed to send item over P2P:", err),
      );
    }

    const snapshot = canvasItems;
    syncDoc((prev) => {
      const prevItems = prev.items ?? [];
      const hasPrev = prevItems.some((i) => i.uid === newItem.uid);
      return {
        ...prev,
        items: hasPrev
          ? prevItems.map((i) => (i.uid === newItem.uid ? newItem : i))
          : [...prevItems, newItem],
      };
    });
  }

  async function handleImageUpload(e) {
    const file = e.currentTarget.files?.[0];
    if (!file || !canvasEl) return;

    uploading = true;
    try {
      const { dataUrl } = await compressImageFile(file, 600, 0.78);
      const clamped = clampPosition(uploadX, uploadY, uploadSize, uploadSize);

      const uploadedItem = {
        uid: crypto.randomUUID(),
        src: dataUrl,
        x: clamped.x,
        y: clamped.y,
        size: uploadSize,
      };

      upsertCanvasItem(uploadedItem, { broadcast: true });
    } finally {
      uploading = false;
      e.currentTarget.value = "";
    }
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
    const uid = dragState.uid;
    dragState = null;

    if (kind === "item") {
      const movedItem = canvasItems.find((i) => i.uid === uid);
      if (movedItem && sendItemAction) {
        sendItemAction(movedItem).catch((err) =>
          console.warn("Failed to sync moved item:", err),
        );
      }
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

    upsertCanvasItem(nextItem, { broadcast: true });
  }

  onMount(() => {
    let room;
    let unsubItemMessage;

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
        room.onUserJoin(({ userId }) => {
          console.log(userId, "joined");
          for (const item of canvasItems) {
            sendItemAction?.(item, userId)?.catch?.(() => {});
          }
        });
        room.onUserLeave(({ userId }) => console.log(userId, "left"));

        const canvasItemAction = room.makeAction("canvasItem");
        sendItemAction = (item, targetUserId) => {
          if (targetUserId) {
            return canvasItemAction.send(item, { target: targetUserId });
          }
          return canvasItemAction.send(item);
        };

        unsubItemMessage = canvasItemAction.onMessage((incomingItem) => {
          if (!incomingItem?.uid || !incomingItem?.src) return;
          upsertCanvasItem(incomingItem, { broadcast: false });
        });

        const { userId, peerId } = await room.getSelf();
        console.log(`user ${userId} on tab ${peerId}`);

        docState = room.makeState("doc", {
          items: [],
          texts: [],
        });

        docState.onChange((next) => {
          if (dragState) return;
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
      unsubItemMessage?.();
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

<div class="upload-bar">
  <label>
    Upload image:
    <input type="file" accept="image/*" onchange={handleImageUpload} disabled={uploading} />
  </label>
  <label>
    X: <input type="number" bind:value={uploadX} min="0" max="520" style="width: 64px" />
  </label>
  <label>
    Y: <input type="number" bind:value={uploadY} min="0" max="320" style="width: 64px" />
  </label>
  <label>
    Size: <input type="number" bind:value={uploadSize} min="24" max="240" style="width: 64px" />
  </label>
  {#if uploading}
    <span>Compressing...</span>
  {/if}
</div>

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
  .upload-bar,
  .text-bar {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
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