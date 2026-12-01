<script>
fluid.def("fluid.demos.colourBox", {
    $layers: "fluid.topLevelWidget",
    preferredSize: {
        w: 260,
        h: 220
    },
    state: {
        $reactiveRoot: {
            colour: "#ececec"
        }
    }
});
</script>

<template>
    <div class="colourbox">
        <div class="colourbox-box" style="background-color: @{state.colour}"></div>
        <div class="colourbox-buttons">
            <button class="colourbox-button colourbox-button-red" @onclick="{self}.state.colour = red">Red</button>
            <button class="colourbox-button colourbox-button-green" @onclick="{self}.state.colour = green">Green</button>
            <button class="colourbox-button colourbox-button-blue" @onclick="{self}.state.colour = blue">Blue</button>
        </div>
    </div>
</template>

<style>
.colourbox {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 16px;
    padding: 16px;
    box-sizing: border-box;
    background-color: #fff;
    font-family: sans-serif;
}

.colourbox-box {
    width: 160px;
    height: 160px;
    border-radius: 10px;
    border: 1px solid #ccc;
}

.colourbox-buttons {
    display: flex;
    gap: 8px;
}

.colourbox-button {
    padding: 8px 16px;
    border: none;
    border-radius: 6px;
    color: #fff;
    font: inherit;
    cursor: pointer;
}

.colourbox-button-red {
    background-color: #e53935;
}

.colourbox-button-green {
    background-color: #43a047;
}

.colourbox-button-blue {
    background-color: #1e88e5;
}
</style>

<provenance>
    <model>IFM/K2-Horizon-375B-A23B</model>
    <prompt>Produce a widget with three buttons, red, green and blue which change the colour of a box</prompt>
    <datestamp>2026-12-01T15:12:57.139Z</datestamp>
</provenance>
