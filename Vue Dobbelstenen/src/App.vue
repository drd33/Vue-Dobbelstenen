<script setup>
import {ref, computed} from 'vue';

const rolls = ref([]);

const getRandomNumber = max => {
    return Math.floor(Math.random() * max) + 1;
};

const rollDice = () => {
    while (rolls.value.length != 0) {
        rolls.value.pop();
    }
    while (rolls.value.length <= 7) {
        const newRoll = {id: rolls.value.length + 1, result: getRandomNumber(6)};
        rolls.value.push(newRoll);
    }
};

const ones = computed(() => {
    return rolls.value.filter(roll => roll.result === 1);
});

const numberOfOnes = computed(() => {
    return ones.value.length;
});

const twos = computed(() => {
    return rolls.value.filter(roll => roll.result === 2);
});

const numberOfTwos = computed(() => {
    return twos.value.length;
});

const threes = computed(() => {
    return rolls.value.filter(roll => roll.result === 3);
});

const numberOfThrees = computed(() => {
    return threes.value.length;
});

const fours = computed(() => {
    return rolls.value.filter(roll => roll.result === 4);
});

const numberOfFours = computed(() => {
    return fours.value.length;
});

const fives = computed(() => {
    return rolls.value.filter(roll => roll.result === 5);
});

const numberOfFives = computed(() => {
    return fives.value.length;
});

const sixes = computed(() => {
    return rolls.value.filter(roll => roll.result === 6);
});

const numberOfSixes = computed(() => {
    return sixes.value.length;
});
</script>

<template>
    <div>
        <ul>
            <li v-for="(roll, id) in rolls" :key="id">Roll {{ roll.id }}: {{ roll.result }}</li>
        </ul>
        <button @click="rollDice">Roll</button>
        <table>
            <tr>
                <th>Getal</th>
                <th>Aantal</th>
            </tr>
            <tr>
                <td>1</td>
                <td>{{ numberOfOnes }}</td>
            </tr>
            <tr>
                <td>2</td>
                <td>{{ numberOfTwos }}</td>
            </tr>
            <tr>
                <td>3</td>
                <td>{{ numberOfThrees }}</td>
            </tr>
            <tr>
                <td>4</td>
                <td>{{ numberOfFours }}</td>
            </tr>
            <tr>
                <td>5</td>
                <td>{{ numberOfFives }}</td>
            </tr>
            <tr>
                <td>6</td>
                <td>{{ numberOfSixes }}</td>
            </tr>
        </table>
    </div>
</template>

<style scoped></style>
