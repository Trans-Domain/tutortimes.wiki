- Quiz
    - Create Quiz
    - Update Quiz
    - Find All Quizzes (In a particular organization)
    - View All Quizzes a Tutor Owns
    - Find One Quiz
    - Delete One Quiz

```js
  router.post("/create-quiz", test.quiz.create);
  router.put("/update-quiz", test.quiz.update);
  router.get("/find-all-quizzes", test.quiz.findAll);
  router.get("/find-tutors-quizzes", test.quiz.viewTutors);
  router.get("/find-one-quiz", test.quiz.findOne);
  router.delete("/delete-quiz", test.quiz.delete);
```