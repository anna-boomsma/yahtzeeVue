<script setup>
import { computed } from 'vue';

const diceNames = ['Enen', 'Tweeen', 'Drieen', 'Vieren', 'Vijven', 'Zessen']
const bottomScoreNames = ['Three of a kind', 'Carré', 'Full house (25)', 'Kleine straat (30)', 'Grote straat (40)','Yahtzee (50)','Kans' ]
const dice = defineModel();
const count = computed(() => {
    const counted = {
    1: 0,
    2: 0,
    3: 0,
    4: 0,
    5: 0,
    6: 0,
    };

    for (let i = 0 ; i < dice.value.length ; i++){
        const die = dice.value[i];
        counted[die]++;
    }
    return counted;
});

const countValues = computed(() =>{
    return Object.values(count.value)
});

const diceTotal =  computed(() => {
    return dice.value.reduce((total, die) => total + die, 0);
});

const upperScores = computed(() => {
    const upperTotals = [];
    for (const key in count.value) {
        upperTotals.push(key * count.value[key]);
    }
    return upperTotals;
});

const upperSubtotalScore = computed(() => {
    return upperScores.value.reduce((total, score) => total + score, 0);
})

const bonus = computed(() => {
    return upperSubtotalScore.value >= 63 ? 35 : 0;
})

const upperTotalScore = computed(() => {
    return upperSubtotalScore.value + bonus.value
})

const highestCount = computed(() => {
    return Math.max(...countValues.value)
});

const threeOfAKind = computed(() => {
    return highestCount.value >= 3 ? diceTotal.value : 0;
});

const fourOfAKind = computed(() => {
    return highestCount.value >= 4 ? diceTotal.value : 0;
});

const yahtzee = computed(() => {
    return highestCount.value === 5 ? 50 : 0;
});

const fullHouse = computed(() => {
    return countValues.value.includes(2) && countValues.value.includes(3) ? 25 : 0;
});

const largestStraightLength = computed(() => {
    let currentStraight = 0;
    let longestStraight = 0;
    for (let i = 0; i < countValues.value.length; i++) {
        if (countValues.value[i] >= 1) {
      currentStraight++;
      longestStraight = Math.max(currentStraight, longestStraight);
        } else {
      currentStraight = 0;
      }
    }
  return longestStraight

})

const smallStraight = computed(() => {
    return largestStraightLength.value >= 4 ? 30 : 0;
})

const largeStraight = computed(() => {
    return largestStraightLength.value >= 5 ? 40 : 0;
})

const bottomScores = computed(() => {
    return [threeOfAKind.value, fourOfAKind.value, fullHouse.value, smallStraight.value, largeStraight.value, yahtzee.value, diceTotal.value]
})

const bottomTotal = computed(() => {
    return bottomScores.value.reduce((total, score) => total + score, 0);
});

const grandTotal = computed(() => {
    return upperTotalScore.value + bottomTotal.value
})


</script>

<template>
<table class="scoreTable">

        <!-- Upper section -->
        <tr class="sectionHeader"><td colspan="2">Bovenste deel</td></tr>
        <tr v-for="(score, index) in upperScores" :key="index" ><td>{{ diceNames[index] }}</td><td class="score upperScore">{{ score }}</td></tr>
        
        <tr class="total"><td>Subtotaal</td><td class="score">{{ upperSubtotalScore }}</td></tr>
        <tr><td>Bonus (bij 63 of meer: 35)</td><td class="score">{{ bonus }}</td></tr>
        <tr class="total"><td>Totaal boven</td><td class="score">{{ upperTotalScore }}</td></tr>

        <!-- Lower section -->
        <tr class="sectionHeader"><td colspan="2">Onderste deel</td></tr>
        <tr v-for="(score, index) in bottomScores" :key="index"><td>{{ bottomScoreNames[index] }}</td><td class="score lowerScore">{{ score }}</td></tr>

        <tr class="total"><td>Totaal onder</td><td class="score">{{ bottomTotal }}</td></tr>

        <tr class="grandTotal"><td>Eindtotaal</td><td class="score">{{ grandTotal }}</td></tr>
    </table>

</template>

<style scoped>
.scoreTable {
    margin: 24px auto 48px;
    min-width: 340px;
    border-collapse: separate;
    border-spacing: 0;
    border: 1px solid var(--border);
    border-radius: 12px;
    overflow: hidden;
    box-shadow: var(--shadow);
    text-align: left;
}

.scoreTable td {
    padding: 8px 16px;
    border-bottom: 1px solid var(--border);
}

.scoreTable tr:last-child td {
    border-bottom: none;
}

.scoreTable tr:hover td {
    background: var(--accent-bg);
}

.score {
    text-align: right;
    font-family: var(--mono);
    font-weight: 600;
    color: var(--text-h);
    min-width: 48px;
}

.sectionHeader td {
    background: var(--accent);
    color: #fff;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 1px;
    font-size: 14px;
}

.scoreTable .sectionHeader:hover td {
    background: var(--accent);
}

.total td {
    background: var(--code-bg);
    font-weight: 600;
    color: var(--text-h);
}

.grandTotal td {
    background: var(--accent-bg);
    border-top: 2px solid var(--accent);
    font-size: 20px;
    font-weight: 700;
    color: var(--accent);
}
</style>
