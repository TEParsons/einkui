<script>
    import { Label } from "../label";
    import { untrack, setContext } from "svelte";

    /**
     * @import { Snippet } from 'svelte'
     * 
     * @typedef Props
     * @property {boolean} shown Whether this dialog is shown, bindable
     * @property {(evt) => undefined} onopen Function to call when dialog opens
     * @property {(evt:"OK"|"CANCEL"|"YES"|"NO") => undefined} onclose Function to call when the dialog closes
     * @property {string|Snippet} [title] Title to display at the top of this dialog
     * @property {boolean} flush No padding
     * @property {boolean} tight Less padding
     * @property {boolean} comfy More padding
     * @property {Snippet} [buttons] Snippet describing this dialog's buttons
     * @property {Snippet} children Child elements are rendered as the dialog's contennts
     * @property {object<any>} props Other props are passed through to the underlying <dialog>
     */

    /** @type {Props} */
    let {
        shown=$bindable(),
        onopen=() => {},
        onclose=() => {},
        title=undefined,
        flush=false,
        tight=false,
        comfy=false,
        buttons:buttonsSnippet=undefined,
        children,
        ...props
    } = $props();

    // keep track of dialog context for child elements
    let context = $state({
        handle: undefined,
        setShown: value => shown = value,
        onclose: (evt) => onclose?.(evt),
        buttons: {}
    })
    setContext("einkui-dialog", context)
    // extract unpositioned buttons
    let unpositionedButtons = $derived((({ 
        OK,
        CANCEL,
        APPLY,
        YES,
        NO,
        HELP,
        ...other 
    }) => other)(context.buttons))
    // show/hide according to bindable
    $effect(() => {
        if (shown) {
            untrack(() => onopen())
            context.handle.showModal()
        } else {
            context.handle.close()
        }
    })
</script>

<dialog
    bind:this={context.handle}
    class:flush
    class:tight
    class:comfy
    {...props}
>
    {#if title}
        <div 
            class=dialog-title
        >
            <Label 
                value={title}
            />
        </div>
    {/if}
    <div
        class=dialog-content
    >
        {@render children?.()}
    </div>
    {#if buttonsSnippet}
        <div class=dialog-buttons>
            {@render context.buttons.HELP?.snippet()}
            <div class=gap></div>
            {@render context.buttons.CANCEL?.snippet()}
            {@render buttonsSnippet()}
            {#each Object.values(unpositionedButtons) as otherButton}
                {@render otherButton.snippet?.()}
            {/each}
            {@render context.buttons.YES?.snippet()}
            {@render context.buttons.NO?.snippet()}
            {@render context.buttons.APPLY?.snippet()}
            {@render context.buttons.OK?.snippet()}
        </div>
    {/if}
</dialog>

<style>
    dialog {
        padding: 0;
        background-color: var(--einkui-color-base);
        color: var(--einkui-color-text-on-base);
        height: min-content;
        max-height: 90vh;
        width: 80vw;
    }
    dialog[open] {
        display: flex;
        flex-direction: column;
        gap: var(--einkui-dialog-marginals-padding);
    }
    .dialog-content {
        overflow-y: auto;
    }
    .dialog-buttons {
        display: flex;
        flex-direction: row;
        gap: .5rem;
        border-top: 1px solid var(--einkui-color-mantle);
        padding: var(--einkui-dialog-marginals-padding);
    }
    .dialog-title {
        margin-top: var(--einkui-dialog-marginals-padding);
        font-size: 1.5em;
        font-weight: bold;
    }
    .gap {
        flex-grow: 1
    }

    /* Spacing */
    dialog {
        padding: .5em .7em;
        --einkui-dialog-marginals-padding: .5em;
    }
    .flush {
        padding: 0;
        --einkui-dialog-marginals-padding: 0;
    }
    .tight {
        padding: .3em .4em;
        --einkui-dialog-marginals-padding: .3em;
    }
    .comfy {
        padding: .8em 1.1em;
        --einkui-dialog-marginals-padding: .8em;
    }
</style>
