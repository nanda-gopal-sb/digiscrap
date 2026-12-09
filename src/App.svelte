<script>
  import { joinRoom } from "trystero";
  import { onMount } from "svelte";
  import ImagePicker from "./lib/ImagePicker.svelte";

  let pickedId = $state(null);
  let pickedItem = $state(null);
  let title = $state("Untitled");
  let body = $state("");
  let canvasItems = $state([]);

  let canvasEl;
  let docState;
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

  async function redrawCanvas() {
    if (!canvasEl) return;
    const ctx = canvasEl.getContext("2d");
    ctx.clearRect(0, 0, canvasEl.width, canvasEl.height);

    for (const item of canvasItems) {
      const img = await loadImage(item.src);
      ctx.drawImage(img, item.x, item.y, item.size, item.size);
    }
  }

  function syncDoc(updater) {
    docState?.set((prev) => {
      const base = prev ?? { title: "Untitled", body: "", items: [] };
      return updater(base);
    });
  }

  function onBodyInput(e) {
    const nextBody = e.currentTarget.value;
    body = nextBody;
    syncDoc((prev) => ({ ...prev, body: nextBody }));
  }

  function onTitleInput(e) {
    const nextTitle = e.currentTarget.value;
    title = nextTitle;
    syncDoc((prev) => ({ ...prev, title: nextTitle }));
  }

  function handleDrop(e) {
    e.preventDefault();
    if (!pickedItem || !canvasEl) return;

    const rect = canvasEl.getBoundingClientRect();
    const scaleX = canvasEl.width / rect.width;
    const scaleY = canvasEl.height / rect.height;
    const size = 64;
    const x = (e.clientX - rect.left) * scaleX - size / 2;
    const y = (e.clientY - rect.top) * scaleY - size / 2;

    const nextItem = {
      uid: crypto.randomUUID(),
      src: pickedItem.src,
      x,
      y,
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
          title: "Untitled",
          body: "",
          items: [],
        });

        docState.onChange((next, { userId: writerId }) => {
          if (writerId === userId) return;
          if (next.title !== undefined) title = next.title;
          if (next.body !== undefined) body = next.body;
          if (Array.isArray(next.items)) {
            canvasItems = next.items;
            redrawCanvas();
          }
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

<input value={title} oninput={onTitleInput} placeholder="Title" />
<textarea
  value={body}
  oninput={onBodyInput}
  rows="6"
  placeholder="Start typing..."></textarea>

<ImagePicker
  bind:selectedId={pickedId}
  onSelect={(item) => {
    pickedItem = item;
  }}
/>

<canvas
  bind:this={canvasEl}
  width="600"
  height="400"
  ondragover={(e) => e.preventDefault()}
  ondrop={handleDrop}
></canvas>

<style>
  canvas {
    display: block;
    margin-top: 0.75rem;
    border: 1px solid #888;
  }
</style>