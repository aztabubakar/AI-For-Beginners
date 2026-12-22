<template>
  <div class="card">
    <p v-if="!activeQuiz">Sorry, wrong number!</p>
    <div v-else>
      <h3 v-if="complete" class="message complete">{{ quizGroup.complete }}</h3>
      <div v-else>
        <h3 v-if="error" class="error">{{ quizGroup.error }}</h3>
      </div>

      <h1>{{ activeQuiz.title }}</h1>

      <template v-if="!complete">
        <h2>
          {{ activeQuiz.quiz[currentQuestion].questionText }}
        </h2>
        <div>
          <button
            :key="index"
            v-for="(option, index) in activeQuiz.quiz[currentQuestion].answerOptions"
            @click="handleAnswerClick(option.isCorrect, activeQuiz.quiz.length)"
            class="btn ans-btn"
          >
            {{ option.answerText }}
          </button>
        </div>
      </template>
    </div>
  </div>
</template>

<script>
import messages from "@/assets/translations";

export default {
  name: "Quiz",
  data() {
    return {
      currentQuestion: 0,
      complete: false,
      error: false,
    };
  },
  computed: {
    currLocale() {
      return this.$root.locale;
    },
    quizGroup() {
      return messages[this.currLocale][0];
    },
    activeQuiz() {
      const quizId = Number(this.$route.params.id);
      return this.quizGroup.quizzes.find((quiz) => quiz.id === quizId);
    },
  },
  methods: {
    isCorrectAnswer(isCorrect) {
      return isCorrect === true || isCorrect === "true";
    },
    handleAnswerClick(isCorrect, questionCount) {
      if (this.complete) {
        return;
      }
      this.error = false;
      let nextQuestion = this.currentQuestion + 1;
      if (this.isCorrectAnswer(isCorrect)) {
        if (nextQuestion < questionCount) {
          this.currentQuestion = nextQuestion;
        } else {
          this.complete = true;
        }
      } else {
        this.error = true;
      }
    },
  },
};
</script>
