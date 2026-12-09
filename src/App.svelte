<script>
  import { joinRoom } from "trystero";
  import { onMount } from "svelte";

  let title = $state("Untitled");
  let body = $state("");
  let docState;
  const roomId = new URLSearchParams(window.location.search).get("id");

  if (!roomId) {
    const id = crypto.randomUUID();
    window.location.href = `${window.location.origin}?id=${id}`;
  }

  function onBodyInput(e) {
    const nextBody = e.currentTarget.value;
    body = nextBody;
    docState?.set((prev) => ({ ...prev, body: nextBody }));
  }

  function onTitleInput(e) {
    const nextTitle = e.currentTarget.value;
    title = nextTitle;
    docState?.set((prev) => ({ ...prev, title: nextTitle }));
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

        docState = room.makeState("doc", { title: "Untitled", body: "" });

        docState.onChange((next, { userId: writerId }) => {
          if (writerId === userId) return;
          if (next.title !== undefined) title = next.title;
          if (next.body !== undefined) body = next.body;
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
  rows="10"
  placeholder="Start typing..."></textarea>

<button onclick={() => {}}> Save </button>
