```js

{ 
 entities: {
    users: { 
       1: {
         id: 1,   
      email: "lknope@pawnee.gov", 
   username: "lknope", 
   quizIds: [1,3,4,6,7]
       }
     }
  quizzes: {
       2: {
         id: 2, 
         title: "Pawnee History, 
       userId: 1
    questionIds: [8,9,10,11,12,13,14]
          }
       4: { 
         id: 4, 
        title: "Previous Mouse Rat names", 
     userId: 3
    questionIds: [20,21,22,23,24,25,26]
        }
    } 
   questions: {
       2: {
         id: 2, 
       body: Who was the first Mayor of Pawnee?, 
   time_allotted: 30,
         }
   }
   answers: {
          24: {
          id: 24, 
        body: Nothing Rhymes With Orange, 
     correct: true
            }
         35 {
         id: 35, 
       body: Eagleton 
     correct: false

}

   }
 errors: { 
      login: "incorrect username or password",  
      forms: "Please fill in all required fields"
      }
 session: {
      currentUserId: 1
       } 
}
 


slice for questions 
slice for answers 
    

    



   





