<script>
    import { Details } from "../details";
    import { Button } from "../button";
    import { Icon } from "../icon";

    /**
     * @import { Snippet } from 'svelte'
     * 
     * @typedef Props
     * @property {boolean} expanded Whether the dialog is shown
     * @property {(evt:undefined, expanded:boolean) => undefined} ontoggle Function to execute when the expanded state changes
     * @property {(evt:undefined) => undefined} onopen Function to call when the dialog opens
     * @property {(evt:"OK"|"CANCEL"|"YES"|"NO") => undefined} onclose Function to call when the dialog closes
     * @property {string|Snippet} [title] Title for the dialog
     * @property {boolean} flush No padding on the button and dialog
     * @property {boolean} tight Less padding on the button and dialog
     * @property {boolean} comfy More padding on the button and dialog
     * @property {boolean} ghost Removes button border to show just text/icon
     * @property {boolean} square Removes button border-radius to square the corners
     * @property {boolean} stretch Allow this button to stretch within its layout
     * @property {boolean} disabled Disable the button
     * @property {Snippet} [buttons] Buttons to include in the dialog
     * @property {Snippet} children Child elements are rendered in the dialog
     * @property {object<any>} props Other props are passed through to the underlying <Dialog>
     */

    /** @type {Props} */
    let {
        expanded=$bindable(),
        ontoggle=(evt, expanded) => {},
        onopen=(evt) => {},
        onclose=(evt) => {},
        title=undefined,
        flush=false,
        small=false,
        tight=false,
        large=false,
        comfy=false,
        ghost=false,
        square=false,
        stretch=false,
        buttons=undefined,
        children,
        ...props
    } = $props()
</script>

<Details
    bind:expanded={expanded}
    ontoggle={ontoggle}
    onopen={onopen}
    onclose={onclose}
    title={title}
    buttons={buttons}
    flush={flush}
    tight={tight}
    comfy={comfy}
    children={children}
    {...props}
>
    {#snippet toggle(getExpanded, setExpanded)}
        <Button 
            onclick={evt => setExpanded(true)}
            flush={flush}
            tight={tight}
            comfy={comfy}
            square={square}
            stretch={stretch}
            ghost={ghost}
            primary
        >
            {#snippet icon()}
                <span 
                    class=tooltip-icon
                    class:large
                    class:small
                >
                    <Icon
                        src=𝑖
                        size=1.2em
                    />
                </span>
            {/snippet}
        </Button>
    {/snippet}
</Details>

<style>
    .tooltip-icon {
        font-weight: bold;
        color: var(--einkui-color-text-on-crust);
        margin: -.2em;
    }
</style>