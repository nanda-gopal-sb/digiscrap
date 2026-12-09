<script>
  let { selectedId = $bindable(null), onSelect } = $props();

  const modules = import.meta.glob("../assets/*.{png,jpg,jpeg,webp,svg}", {
    eager: true,
    import: "default",
  });

  const images = Object.entries(modules).map(([path, src]) => {
    const filename = path.split("/").pop() ?? path;
    const label = filename.replace(/\.[^.]+$/, "").replace(/[-_]+/g, " ");
    return { id: filename, label, src };
  });

  function choose(item) {
    selectedId = item.id;
    onSelect?.(item);
  }

  function handleDragStart(e, item) {
    selectedId = item.id;
    onSelect?.(item);
    e.dataTransfer?.setData("text/plain", item.id);
  }
</script>

<div class="picker" role="group" aria-label="Select an image">
  {#each images as item (item.id)}
    {@const isSelected = selectedId === item.id}
    <button
      type="button"
      class:selected={isSelected}
      aria-pressed={isSelected}
      draggable={isSelected}
      onclick={() => choose(item)}
      ondragstart={(e) => handleDragStart(e, item)}
    >
      <img src={item.src} alt={item.label} loading="lazy" />
      <span>{item.label}</span>
      {#if isSelected}
        <small>Selected</small>
      {/if}
    </button>
  {/each}
</div>

<style>
  .picker {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
  }

  button {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.25rem;
    padding: 0.4rem;
    border: 1px solid #888;
    background: transparent;
    color: inherit;
    cursor: pointer;
  }

  button.selected {
    outline: 2px solid currentColor;
  }

  img {
    width: 64px;
    height: 64px;
    object-fit: contain;
  }
</style>