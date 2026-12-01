<script>
    import { marked } from "marked";

    /**
     * @import { Snippet } from 'svelte'
     * 
     * @typedef Props
     * @property {string|Snippet} value Text to render, or a snippet
     * @property {boolean} paragraph Force this text to render in paragraphs, ignored for snippets
     * @property {object<any>} props Other props are passed through to the underlying <span>
     */

    /** @type {Props} */
    let {
        value=$bindable(),
        paragraph:forceParagraph=false,
        ...props
    } = $props()

    let paragraph = $derived(
        typeof value === "string" && (forceParagraph || value.includes("\n") || value.includes("# "))
    )
</script>

<span
    {...props}
>
    {#if typeof value === "function"}
        {@render value()}
    {:else if paragraph}
        {@html marked.parse(value)}
    {:else if typeof value === "string"}
        {@html marked.parseInline(value)}
    {:else}
        {value}
    {/if}
</span>

<style>
    span {
        hyphens: auto;
        line-height: 1em;
    }
</style>