- Question
    - Add One Question
    - Delete One Question
    - Find One Question
    - Edit One Question
    - Find All Questions (In a particular Quiz)

```js
  router.post("/add-question", test.question.add);
  router.delete("/delete-question", test.question.delete);
  router.get("/find-question", test.question.view);
  router.put("/edit-question", test.question.edit);
  router.get("/find-all-questions", test.question.findAllByQuiz);
```