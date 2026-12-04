<!--
  The list in My boards (inside the editor's <dialog class="boards">): your
  boards, the most recently changed first, each with its ⋯ menu, then Export
  and Import. The list itself is the editor's (`boards`); every change goes
  through `change()`.
-->
<script lang="ts">
  import type { BoardStrings } from "../../i18n/ui";
  import { boardIcons as icons } from "../../lib/icons";
  import * as store from "../../lib/board/boards";
  import Court from "./Court.svelte";

  /**
   * `change`: changes the list in localStorage and shows it (false when it couldn't); `readList`: reads it again.
   * `saveNow`: saves the board on the court if its save is still waiting.
   * `onopen`: puts a board on the court; `ondelete`: deletes one, with Undo.
   */
  let {
    strings,
    boards,
    current,
    links,
    inWebApp,
    change,
    readList,
    show,
    saveNow,
    onopen,
    ondelete,
  }: {
    strings: BoardStrings;
    boards: store.Saved[];
    current: string | null;
    links: { link: string; qr: string };
    inWebApp: boolean;
    change: (run: (storage: Storage) => store.Store) => boolean;
    readList: () => store.Store | null;
    show: (text: string) => void;
    saveNow: () => Promise<void>;
    onopen: (s: store.Saved) => void;
    ondelete: (s: store.Saved) => void;
  } = $props();

  const ua = navigator.userAgent;
  /** An iPad says it is a Mac, but has touch. */
  const iPad = /Macintosh/.test(ua) && navigator.maxTouchPoints > 1;
  /** An iPhone or iPad: where Safari clears a site's storage after a week. */
  const onIos = /iPhone|iPad|iPod/.test(ua) || iPad;
  /** Safari on a Mac (Chrome and Edge have no "Version/", Firefox no "Safari/"): the same rule. */
  const onMacSafari = !iPad && /Macintosh/.test(ua) && /Version\/[\d.]+.*Safari\//.test(ua);

  /** Closes the ⋯ menu a button or field sits in. */
  function closeMenu(e?: Event) {
    const menu = (e?.currentTarget as Element | undefined)?.closest("details");
    if (menu) menu.open = false;
  }

  function duplicate(s: store.Saved, e: Event) {
    closeMenu(e);
    const copy = store.copyOf(s, strings["board.copySuffix"]);
    change((storage) => store.update(storage, (list) => ({ ...list, boards: store.put(list.boards, copy) })));
  }

  function deleteSaved(s: store.Saved, e: Event) {
    closeMenu(e);
    ondelete(s);
  }

  /** Export all boards: one file of links, downloaded. The board on the court goes in with its latest change. */
  async function exportAll() {
    await saveNow();
    const editor = new URL("..", location.origin + links.link);
    const text = await store.exportFile(readList()?.boards ?? boards, `${editor}#t=`);
    const a = document.createElement("a");
    a.href = URL.createObjectURL(new Blob([text], { type: "application/json" }));
    // Swedish writes the date as 2026-10-09, in local time.
    a.download = strings["board.exportFile"].replace("{date}", new Date().toLocaleDateString("sv"));
    a.click();
    // Safari on the iPhone asks first whether to download; revoke late, as FileSaver.js does.
    setTimeout(() => URL.revokeObjectURL(a.href), 40_000);
  }

  /** Adds the boards in an exported file to My boards, leaving out those already there; nothing is overwritten. */
  async function importBoards(e: Event) {
    const input = e.currentTarget as HTMLInputElement;
    const file = input.files?.[0];
    input.value = ""; // so the same file can be chosen again
    if (!file) return;
    const found = await store.importFile(await file.text());
    if (!found.length) return show(strings["board.importNone"]);
    let added: store.Saved[] = [];
    const done = change((storage) =>
      store.update(storage, (list) => {
        const next = store.addImported(list.boards, found);
        added = next.added;
        return { ...list, boards: next.boards };
      }),
    );
    if (!done) return show(strings["board.importFailed"]);
    show(
      added.length === 0
        ? strings["board.importKnown"]
        : added.length === 1
          ? strings["board.importedOne"]
          : strings["board.imported"].replace("{count}", String(added.length)),
    );
  }

  /** The most recently changed first. */
  const list = $derived(store.byDate(boards));

  const titleOf = (s: store.Saved) => s.board.title ?? strings["board.untitled"];
  /**
   * A ⋯ menu in My boards opens downward; one that would end below the list's
   * visible part opens upward, if there is more room above (finding 17).
   */
  function placeMenu(e: Event) {
    const menu = e.currentTarget as HTMLDetailsElement;
    menu.classList.remove("up");
    if (!menu.open) return;
    const dialog = menu.closest("dialog")!;
    const panel = menu.querySelector(".actions-panel")!.getBoundingClientRect();
    const at = menu.getBoundingClientRect();
    const top = dialog.querySelector(".boards-bar")!.getBoundingClientRect().bottom;
    const bottom = Math.min(dialog.getBoundingClientRect().bottom, innerHeight);
    if (panel.bottom > bottom && at.top - top > bottom - at.bottom) menu.classList.add("up");
  }

  const moreFor = (title?: string) => (title ? strings["board.moreFor"].replace("{title}", title) : strings["board.moreForUntitled"]);
  const date = (at: number) =>
    new Date(at).toLocaleDateString(document.documentElement.lang, { day: "numeric", month: "short" });
</script>

{#if boards.length === 0}
  <p class="empty">{strings["board.noBoards"]}</p>
{/if}
{#if list.length}
  <ul>
    {#each list as s (s.id)}
      <li class:current={s.id === current}>
        <button type="button" class="open" onclick={() => onopen(s)}>
          <span class="thumb" aria-hidden="true"><Court board={s.board} label={titleOf(s)} /></span>
          <span class="name">{titleOf(s)}</span>
          <time datetime={new Date(s.at).toISOString()}>{date(s.at)}</time>
        </button>
        <details class="actions" ontoggle={placeMenu}>
          <summary aria-label={moreFor(s.board.title)} title={moreFor(s.board.title)}>
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d={icons.more} /></svg>
          </summary>
          <div class="actions-panel">
            <button type="button" onclick={(e) => duplicate(s, e)}>{strings["board.duplicate"]}</button>
            <button type="button" class="delete-board" onclick={(e) => deleteSaved(s, e)}>{strings["board.delete"]}</button>
          </div>
        </details>
      </li>
    {/each}
  </ul>
{/if}
<!-- After the list: you use it now and then, the list every training. -->
<div class="backup">
  {#if boards.length}
    <p>{strings["board.exportHint"]}</p>
    <button type="button" onclick={exportAll}>{strings["board.exportAll"]}</button>
  {/if}
  <label>
    {strings["board.import"]}
    <input type="file" accept=".json,application/json" onchange={importBoards} />
  </label>
  <!-- Under the buttons, so it moves nothing that was there. -->
  <!-- On a Mac also in a web app in the Dock: whether the rule applies there isn't documented. -->
  {#if boards.length && ((onIos && !inWebApp) || onMacSafari)}
    <p class="tip">{strings[onIos ? "board.homeScreenTip" : "board.macSafariTip"]}</p>
  {/if}
</div>
