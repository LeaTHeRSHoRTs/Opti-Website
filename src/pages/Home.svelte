<script lang="ts">
</script>

<div class="content">
    <div class="top">
        <h1>Opti</h1>
        <sub>Power that's simply <u>there</u>.</sub>
    </div>
    <div class="two-column">
        <div class="big">Opti Logo Animated</div>
        <p>Opti is a JavaScript module built to stop people from importing utility functions and wrappers for object that could otherwise be added using javascript prototypes.</p>
    </div>
</div>

<style lang="scss">
    @use "../lib/styles/variables.scss" as *;
    @use "sass:list";

    $glow: list.nth($background, 3);
    $base: list.nth($background, 4);

    @keyframes ambientGlow {
        0% { background-position: 0% 0%; }
        20% { background-position: 10% 0%; }
        40% { background-position: 100% 20%; }
        60% { background-position: 50% 50%; }
        80% { background-position: 0% 80%; }
        100% { background-position: 0% 0%; }
    }

    h1 {
        font-size: 4rem;
        padding: .5rem;
    }

    sub {
        font-size: 1rem;
    }
    
    .top {
        color: #ddd;
        min-height: 100vh;
        width: 100%;

        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;

        background: radial-gradient(
            ellipse at 50% 40%,
            list.nth($background, 2) 0%,
            transparent 70%
        ), list.nth($background, 4);

        background-size: 150% 150%;
        animation: ambientGlow 8s ease-in-out infinite alternate;
        border-bottom: 2px solid white;
    }

    .two-column {
        display: grid;
        grid-template-columns: 2fr 3fr;
        gap: 1rem;
        margin: 1rem;

        & > .big, & > p {
            display: flex;
            align-items: center;
            justify-content: center;
            border: .5rem solid $glow;
            border-radius: 20px;

            /* Ensures that the containers look at least kind of square */
            padding: 5rem 1rem;
        }
    }
</style>
