- Users
    - Organization
        - Create Organization
        - Find One Organization
        - Find All Organizations
        - Update One Organization
        - Delete One Organization
        - Organization Login
    - Tutors
        - Create Tutor
        - Find All Tutors (In a particular organization)
        - Find One Tutor
        - Update Tutor Info
        - Delete One Tutor
        - Tutor Login
    - Students
        - Create Student
        - Find All Students (In a particular organization)
        - Find One Student
        - Update Student Info
        - Delete One Student
        - Student Login

- Evaluation
    - Quiz
        - Create Quiz
        - Update Quiz
        - Find All Quizzes (In a particular organization)
        - View All Quizzes a Tutor Owns
        - Find One Quiz
        - Delete One Quiz
    - Question
        - Add One Question
        - Delete One Question
        - Find One Question
        - Edit One Question
        - Find All Questions (In a particular Quiz)

## Organization
```js
  router.post("/create-organization", user.organization.create);
  router.get("/find-organization/:name", user.organization.find);
  router.get("/find-all-organizations", user.organization.findAll);
  router.put("/update-organization", user.organization.update);
  router.delete("/delete-organization", user.organization.delete);
  router.get("/organization-login", user.organization.login);
```
## Tutors
```js
  router.post("/create-tutor", user.tutor.create);
  router.get("/find-all-tutors", user.tutor.findAll);
  router.get("/find-one-tutor/:id", user.tutor.findOne);
  router.put("/update-tutor-info", user.tutor.update);
  router.delete("/delete-tutor", user.tutor.delete);
  router.get("/tutor-login", user.tutor.login);
```
## Students
```js
  router.post("/create-student", user.student.create);
  router.get("/find-all-students", user.student.findAll);
  router.get("/find-one-student/:id", user.student.findOne);
  router.put("/update-student-info", user.student.update);
  router.delete("/delete-student", user.student.delete);
  router.get("/student-login", user.student.login);
```
## Quiz
```js
  router.post("/create-quiz", test.quiz.create);
  router.put("/update-quiz", test.quiz.update);
  router.get("/find-all-quizzes", test.quiz.findAll);
  router.get("/find-tutors-quizzes", test.quiz.viewTutors);
  router.get("/find-one-quiz", test.quiz.findOne);
  router.delete("/delete-quiz", test.quiz.delete);
```
## Question
```js
  router.post("/add-question", test.question.add);
  router.delete("/delete-question", test.question.delete);
  router.get("/find-question", test.question.view);
  router.put("/edit-question", test.question.edit);
  router.get("/find-all-questions", test.question.findAllByQuiz);
```
