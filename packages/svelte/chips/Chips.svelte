<script>
    import InputContainer from "../input/InputContainer.svelte";
    import { Array, ArrayItem } from "../array";
    import { TextInput } from "../input";
    import { Button, RadioButton } from "../button";
    import { Dialog, DialogButton } from "../dialog";
    import { translate } from "..";

    /**
     * @import { Snippet } from 'svelte'
     * 
     * @typedef Props
     * @property {array} [options] Provide an array of options to limit the allowed cards
     * @property {string|Snippet} [label] Label for this input, or a snippet to render in its place
     * @property {string|Snippet} [icon] Icon for this input, or a snippet to render in its place
     * @property {boolean} unique Only allow one of each item
     * @property {boolean} line Draw a line under the control to mark it as an input
     * @property {boolean} flush No padding between and within chips
     * @property {boolean} tight Less padding between and within chips
     * @property {boolean} comfy More padding between and within chips
     * @property {boolean} ghost Removes border to show just content
     * @property {boolean} square Remove border-radius to square the corners
     * @property {boolean} vertical Arrange chips vertically rather than horizontally
     * @property {Snippet} children Child elements are rendered inbetween the last chip and the add button
     * @property {object<any>} props Other props are passed through to the ctrl snippet
     */

    /** @type {Props} */
    let {
        value=$bindable(),
        options=undefined,
        label=undefined,
        icon=undefined,
        unique=false,
        flush=false,
        tight=false,
        comfy=false,
        ghost=false,
        square=false,
        vertical=false,
        readonly=false,
        children=undefined,
        disabled=false,
        ...props
    } = $props()

    // make sure value is always iterable
    $effect(() => {
        if (!value) value = []
    })
    // control dialogs
    let show = $state({
        addDlg: false
    });
    // operate within dialog on a temporary state which is applied on OK
    let temp = $state.raw("")
    // keep items unique
    $effect(() => {
        if (unique) {
            value.splice(0, value.length, ...new Set(value))
        }
    })
</script>

<InputContainer
    label={label}
    icon={icon}
>
    {#snippet ctrl()}
        <div 
            class=chips-container
            class:flush
            class:tight
            class:comfy
            class:vertical
        >
            {#each value as chip, i}
                <div 
                    class=chip
                    class:flush
                    class:tight
                    class:comfy
                    class:ghost
                    class:square
                >
                    {chip}
                    {#if !readonly}
                        <Button 
                            icon="✕"
                            onclick={evt => value.splice(i, 1)}
                            flush
                            small
                            ghost
                            disabled={disabled}
                        />
                    {/if}
                </div>
            {/each}
            {@render children?.()}
            {#if !readonly}
                <Button 
                    icon="＋"
                    onclick={evt => show.addDlg = true}
                    primary
                    small
                    disabled={disabled}
                />
            {/if}
        </div>
    {/snippet}
</InputContainer>

<Dialog
    title={translate("New item")}
    onopen={evt => temp = ""}
    bind:shown={show.addDlg}
>
    {#if options}
        <Array 
            flush={flush}
            tight={tight}
            comfy={comfy}
            ghost
        >
            {#each options as option}
                <ArrayItem>
                    <RadioButton 
                        bind:selection={temp}
                        value={option}
                        label={option}
                        flush={flush}
                        tight={tight}
                        comfy={comfy}
                        ghost={ghost}
                        square={square}
                        stretch
                        center
                        disabled={unique && value?.includes(option)}
                    />
                </ArrayItem>
            {/each}
        </Array>
    {:else}
        <TextInput 
            bind:value={temp}
        />
    {/if}
    {#snippet buttons()}
        <DialogButton 
            action=OK 
            onclick={evt => value.push($state.snapshot(temp))}
        />
        <DialogButton action=CANCEL />
    {/snippet}
</Dialog>

<style>
    .chips-container {
        display: flex;
        flex-direction: row;
        flex-wrap: wrap;
    }
    .chip {
        display: flex;
        align-items: center;
        flex-direction: row;
        gap: .5em;
        border: 1px solid var(--einkui-color-mantle);
        border-radius: .5rem;
    }

    /* Padding */
    .chip {
        padding: .2em .5em;
    }
    .chip.flush {
        padding: 0;
    }
    .chip.tight {
        padding: .1em .3em;
    }
    .chip.comfy {
        padding: .4em 1em;
    }

    .chips-container {
        gap: .3rem;
    }
    .chips-container.flush {
        gap: 0;
    }
    .chips-container.tight {
        gap: .15rem;
    }
    .chips-container.comfy {
        gap: .6rem;
    }
</style>