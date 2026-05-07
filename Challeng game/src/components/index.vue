<template>
  <div class="game"> <!-- game wrapper -->
    <h1>Whack-a-Mole Game</h1> <!-- game title -->
    <hr> <!-- separator line -->

    <h2>Score: {{ score }}</h2> <!-- show current score -->
    <h2>Level: {{ currentLevel }} / {{ maxLevel }}</h2> <!-- show current level -->
    <h3>Time: {{ timeLeft }}</h3> <!-- show remaining time -->

    <div class="controls"> <!-- controls container -->
      <button v-if="!gameActive && currentLevel === 1" @click="startGame">
        Start Game
      </button> <!-- start game button only on first level before game starts -->

      <label>
        Difficulty:
        <select v-model="difficulty" :disabled="gameActive">
          <option value="easy">Easy</option>
          <option value="medium">Medium</option>
          <option value="hard">Hard</option>
        </select> <!-- difficulty select disabled while game is active -->
      </label>
    </div>

    <p v-if="gameMessage" class="message">{{ gameMessage }}</p> <!-- message display -->

    <button
      v-if="showNextLevelBtn"
      @click="nextLevel"
      class="next-level-btn"
    >
      Go to Level {{ currentLevel + 1 }} →
    </button> <!-- next level button shown when unlocked -->

    <div class="game-board"> <!-- game board grid -->
      <div v-for="index in 9" :key="index" class="hole"> <!-- 9 holes -->
        <img
          v-if="activeMole === index - 1"
          src="../assets/mole.jpg"
          alt="Mole"
          class="mole"
          @click="hitMole"
        /> <!-- mole image clickable when active -->
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onUnmounted } from "vue"; // import Vue composition API helpers

const activeMole = ref(null); // active mole position index
const score = ref(0); // score for current level
const totalScore = ref(0); // accumulated score across levels
const currentLevel = ref(1); // current level number
const maxLevel = ref(10); // maximum levels allowed
const timeLeft = ref(30); // seconds left in current level
const difficulty = ref("easy"); // selected difficulty level
const gameMessage = ref(""); // current game message shown to user
const gameActive = ref(false); // whether a level is currently running
const showNextLevelBtn = ref(false); // whether next level button is visible

const hitSound = new Audio(new URL("../assets/WON.mp3", import.meta.url)); // hit sound effect file (played when mole is clicked)
const levelUpSound = new Audio(new URL("../assets/level-up.mp3", import.meta.url)); // level-up sound effect file (played when level is completed)
const failSound = new Audio(new URL("../assets/fail.mp3", import.meta.url)); // fail sound effect file (played when level fails)
let moleTimer = null; // interval handle for mole spawning
let countdownTimer = null; // interval handle for countdown

function getMoleTiming() { // compute mole show/hide timing
  const levelFactor = Math.min(currentLevel.value - 1, 9); // increase speed with level
  const base = {
    easy: { interval: 2500, visible: 1200 },
    medium: { interval: 2000, visible: 1000 },
    hard: { interval: 1600, visible: 800 }
  }; // base timing values by difficulty
  const timing = base[difficulty.value]; // selected timing based on difficulty
  return {
    interval: Math.max(600, timing.interval - levelFactor * 120), // minimum interval
    visible: Math.max(500, timing.visible - levelFactor * 60) // minimum visible time
  };
}

function resetLevel() { // reset state for a fresh level
  score.value = 0; // reset score
  timeLeft.value = 30; // reset timer
  activeMole.value = null; // hide mole
  gameMessage.value = ""; // clear message
  showNextLevelBtn.value = false; // hide next level button
}

function startLevel() { // start the current level
  clearInterval(moleTimer); // stop previous mole timer if any
  clearInterval(countdownTimer); // stop previous countdown timer if any

  gameActive.value = true; // mark game active
  showNextLevelBtn.value = false; // hide next level button
  gameMessage.value = ""; // clear any old message

  backgroundSound.loop = true; // enable looping for background sound
  backgroundSound.play().catch(() => {}); // start playing background sound during gameplay

  const timing = getMoleTiming(); // get current mole timing
  showMole(); // show first mole immediately
  moleTimer = setInterval(showMole, timing.interval); // schedule new moles

  countdownTimer = setInterval(() => {
    timeLeft.value -= 1; // decrease time each second
    if (timeLeft.value <= 0) {
      endLevel(); // end level when time runs out
    }
  }, 1000);
}

function startGame() { // start a new game session
  currentLevel.value = 1; // reset to level one
  totalScore.value = 0; // clear total score
  resetLevel(); // reset level state
  startLevel(); // begin level
}

function showMole() { // show a mole in a random hole
  activeMole.value = Math.floor(Math.random() * 9); // random hole index
  const timing = getMoleTiming(); // current timing values
  setTimeout(() => {
    activeMole.value = null; // hide mole after visible time
  }, timing.visible);
}

function hitMole() { // handle clicking the mole
  score.value += 10; // add 10 points
  activeMole.value = null; // hide the mole
  hitSound.currentTime = 0; // rewind hit sound
  hitSound.play().catch(() => {}); // play hit sound when mole is clicked

  if (score.value === 100) { // if exact 100 points reached
    gameMessage.value = "conz you didt"; // congratulation message
  }
}

function endLevel() { // end the current level
  clearInterval(moleTimer); // clear mole timer
  clearInterval(countdownTimer); // clear countdown timer
  activeMole.value = null; // hide any mole
  gameActive.value = false; // mark game inactive

  backgroundSound.pause(); // pause background sound when level ends
  backgroundSound.currentTime = 0; // reset background sound to start

  totalScore.value += score.value; // add level score to total

  if (currentLevel.value < maxLevel.value) { // if not last level
    if (score.value >= 50) { // if player reached required score
      gameMessage.value = `Level ${currentLevel.value} complete! Score: ${score.value}`; // success message
      showNextLevelBtn.value = true; // unlock next level button
      levelUpSound.currentTime = 0; // rewind level-up sound
      levelUpSound.play().catch(() => {}); // play level-up sound
    } else {
      gameMessage.value = `You need at least 50 points to unlock the next level. Score: ${score.value}`; // failure message
      showNextLevelBtn.value = false; // keep next level locked
      failSound.currentTime = 0; // rewind fail sound
      failSound.play().catch(() => {}); // play fail sound
    }
  } else {
    gameMessage.value = `🎉 All ${maxLevel.value} levels done! Total score: ${totalScore.value}`; // finished all levels message
    showNextLevelBtn.value = false; // no next level button
  }
}

function nextLevel() { // go to the next level
  if (showNextLevelBtn.value && currentLevel.value < maxLevel.value) { // require unlock and not final level
    currentLevel.value += 1; // increment level
    resetLevel(); // reset level state
    startLevel(); // start the next level
  }
}

onUnmounted(() => { // cleanup on component destroy
  clearInterval(moleTimer); // clear mole timer
  clearInterval(countdownTimer); // clear countdown timer
  backgroundSound.pause(); // pause background sound
});
</script>

<style>
.game { /* main game container styling */
  text-align: center;
  font-family: Arial, sans-serif;
}

.controls { /* controls row styling */
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 1rem;
  margin-bottom: 20px;
}

button { /* button base styling */
  padding: 10px 20px;
  cursor: pointer;
  border-radius: 2em;
  border: 2px solid rgb(255, 255, 255);
  background: rgb(0, 0, 0);
  color: white;
  font-weight: bold;
}

button:hover { /* button hover effect */
  background: rgb(50, 50, 50);
  transform: rotate(-5deg);
}

.next-level-btn { /* next level button specific styling */
  padding: 15px 30px;
  font-size: 1.1rem;
  margin: 15px 0;
  background: rgb(0, 150, 0);
  border: 2px solid rgb(0, 200, 0);
}

.next-level-btn:hover { /* next level hover effect */
  background: rgb(0, 180, 0);
}

select { /* dropdown styling */
  padding: 8px;
  border-radius: 1em;
}

select:disabled { /* disabled dropdown styling */
  opacity: 0.6;
  cursor: not-allowed;
}

.message { /* message text styling */
  color: green;
  font-size: 1.1rem;
  margin-bottom: 10px;
  font-weight: bold;
}

.game-board { /* board grid styling */
  width: 330px;
  margin: auto;
  display: grid;
  grid-template-columns: repeat(3, 100px);
  gap: 10px;
}

.hole { /* hole styling */
  width: 100px;
  height: 100px;
  background: rgb(0, 0, 0);
  border-radius: 50%;
  position: relative;
  overflow: hidden;
}
.hole:hover{
color: bisque;
}
.mole { /* mole image styling */
  width: 80px;
  position: absolute;
  top: 10px;
  left: 10px;
  cursor: pointer;
  border-radius: 2em;
  animation: moldPopUp 0.5s ease-out, moldPopDown 0.5s ease-in 0.7s forwards;
}
@keyframes moldPopUp { /* mole pop-up animation */
  from {
    transform: translateY(80px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

@keyframes moldPopDown { /* mole pop-down animation */
  from {
    transform: translateY(0);
    opacity: 1;
  }
  to {
    transform: translateY(80px);
    opacity: 0;
  }
}
</style>