<script>
"use strict";

// A widget with three buttons, red, green and blue, which change the colour of a box
fluid.def("fluid.demos.colourPicker", {
    $layers: "fluid.topLevelWidget",
    preferredSize: {
        w: 260,
        h: 140
    },
    state: {
        $reactiveRoot: {
            boxColour: "grey"
        }
    },
    setBoxColour: {
        $method: {
            func: (state, colour) => {
                state.boxColour = colour;
            },
            args: ["{self}.state", "{0}:colour"]
        }
    }
});
</script>

<template>
    <div class="colour-picker">
        <div class="colour-picker-box" style="background-color: @{state.boxColour}"></div>
        <div class="colour-picker-buttons">
            <button class="colour-picker-button" @onclick="{self}.setBoxColour(red)">Red</button>
            <button class="colour-picker-button" @onclick="{self}.setBoxColour(green)">Green</button>
            <button class="colour-picker-button" @onclick="{self}.setBoxColour(blue)">Blue</button>
        </div>
    </div>
</template>

<style>
.colour-picker {
    display: flex;
    flex-direction: column;
    gap: 12px;
    padding: 12px;
    box-sizing: border-box;
    height: 100%;
    font-family: sans-serif;
}

/* A fixed-size square whose colour follows state.boxColour */
.colour-picker-box {
    width: 100%;
    height: 60px;
    border: 1px solid #bbb;
}

.colour-picker-buttons {
    display: flex;
    gap: 8px;
}

.colour-picker-button {
    flex: 1;
    padding: 8px;
    font: inherit;
    color: #fff;
    border: none;
    cursor: pointer;
}

.colour-picker-button:first-child {
    background-color: #d32f2f;
}

.colour-picker-button:nth-child(2) {
    background-color: #388e3c;
}

.colour-picker-button:nth-child(3) {
    background-color: #1976d2;
}
</style>

<provenance>
    <model>IFM/K2-Horizon-375B-A23B</model>
    <prompt>Create a widget with three buttons, red, green and blue which change the colour of a box</prompt>
    <datestamp>2026-12-03T15:16:15.719Z</datestamp>
</provenance>
