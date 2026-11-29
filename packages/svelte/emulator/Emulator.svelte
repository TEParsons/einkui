<script>
    /**
     * @import { Snippet } from 'svelte'
     * 
     * @typedef Props
     * @property {string} title Title to give content
     * @property {string} src Location to show inside the emulator
     * @property {object<any>} props Other props are passed through to the underlying <iframe>
     */

    /** @type {Props} */
    let {
        title,
        src,
        ...props
    } = $props()
</script>

<div class=container>
    <iframe 
        title={title}
        src={src}
        {...props}
    ></iframe>
    <svg style:position=absolute>
        <filter id='noise-filter'>
            <feTurbulence 
                type='fractalNoise' 
                baseFrequency='0.65' 
                numOctaves='3' 
                stitchTiles='stitch'
            />
        </filter>
    </svg>
    <div class=overlay></div>
</div>

<style>
    .container {
        position: relative;
        flex-grow: 1;
    }
    iframe {
        position: relative;
        width: 100%;
        height: 100%;
        filter: grayscale(100%) sepia(10%) hue-rotate(15deg) contrast(85%);
        border: none;
    }
    .overlay {
        position: absolute;
        inset: 0 0 0 0;
        overflow: hidden;
        filter: url("#noise-filter");
        opacity: 10%;
        pointer-events: none;
    }
</style>