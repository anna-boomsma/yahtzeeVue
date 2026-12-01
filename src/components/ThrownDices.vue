<script setup>

const dice = defineModel();

function rollDice(){
    const rolledDice = []
    for (let i = 0; i < 5; i++) {
        const randomNumber = Math.floor(Math.random() * 6 + 1);
        rolledDice.push(randomNumber)
    }
    dice.value = rolledDice
}

</script>

<template>
    <button @click="rollDice" id="rollButton">Gooien!</button>
    <table class="diceTable">
        <tr>
            <td v-for="(die, index) in dice" :key="index" class="die"> {{ die }}</td>
        </tr>
    </table>
</template>

<style scoped>
#rollButton {
    margin: 32px auto 16px;
    padding: 12px 32px;
    font-size: 18px;
    font-weight: 600;
    color: #fff;
    background: var(--accent);
    border: none;
    border-radius: 999px;
    cursor: pointer;
    box-shadow: var(--shadow);
    transition: transform 0.15s, filter 0.15s;
}

#rollButton:hover {
    filter: brightness(1.1);
    transform: translateY(-2px);
}

#rollButton:active {
    transform: translateY(0) scale(0.97);
}

#rollButton:focus-visible {
    outline: 2px solid var(--accent);
    outline-offset: 3px;
}

.diceTable {
    margin: 0 auto;
    border-spacing: 12px;
    min-height: 80px;
}

.die {
    width: 56px;
    height: 56px;
    text-align: center;
    vertical-align: middle;
    font-size: 28px;
    font-weight: 700;
    color: var(--text-h);
    background: var(--bg);
    border: 2px solid var(--border);
    border-radius: 12px;
    box-shadow: var(--shadow);
}
</style>
