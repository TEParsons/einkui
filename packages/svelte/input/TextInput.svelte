<script>
    import { Stepper } from "../stepper";
    import { DetailsButton } from "../details";
    import { DialogButton } from "../dialog";
    import InputContainer from "../input/InputContainer.svelte";
    import { setContext } from "svelte";

    /**
     * @import { Snippet } from 'svelte'
     * 
     * @typedef Props
     * @property {string} value Value of the text control
     * @property {string} [placeholder] Placeholder value to show when the control is empty
     * @property {string|Snippet} label Label for this control, or snippet to render in its place
     * @property {number} lines Number of lines; if greater than 1, will become a multiline control whose height is set according to this value
     * @property {(evt:PointerEvent) => undefined} onchange Function to call when value changes
     * @property {boolean} flush No padding
     * @property {boolean} tight Less padding
     * @property {boolean} comfy More padding
     * @property {boolean} ghost Removes border to show just text/icon/dropdown arrow
     * @property {boolean} stretch Allow this control to stretch within its layout
     * @property {boolean} disabled Disable the button
     * @property {object<any>} props Other props are passed through to the underlying <input>
     */

    /** @type {Props} */
    let {
        value=$bindable(),
        placeholder=undefined,
        label=undefined,
        lines=1,
        onchange=(evt, value) => {},
        flush=false,
        tight=false,
        comfy=false,
        ghost=false,
        stretch=false,
        disabled=$bindable(),
        ...props
    } = $props()

    // keep track of initial value on open
    let initial = $state.raw();
    // operate on a temporary state which is applied on OK
    let temp = $state.raw();
</script>

<InputContainer
    label={label}
    line={!ghost}
    stretch
>
    {#snippet ctrl(id, parentProps)}
        {#if lines <= 1}
            <input 
                bind:value={value}
                placeholder={placeholder}
                class:flush
                class:tight
                class:comfy
                disabled={disabled}
            />
        {:else}
            <textarea 
                bind:value={value}
                style:height={`calc(${lines}em + ${flush ? 0 : comfy ? 1.6 : tight ? 0.6 : 1}em)`}
                placeholder={placeholder}
                class:flush
                class:tight
                class:comfy
                disabled={disabled}
            ></textarea>
        {/if}
    {/snippet}
</InputContainer>

<style>
    input, 
    textarea {
        border: none;
        outline: none;
        border-radius: 0;
        font-family: var(--einkui-font-main);
        font-size: 1em;
        box-sizing: border-box;
        width: 100%;
        line-height: 1em;
    }
    textarea {
        resize: vertical;
    }

    /* Padding */
    input, 
    textarea {
        padding: .5em .7em;
    }
    input, 
    textarea.flush {
        padding: 0;
    }
    input, 
    textarea.tight {
        padding: .3em .4em;
    }
    input, 
    textarea.comfy {
        padding: .8em 1.1em;
    }
</style>