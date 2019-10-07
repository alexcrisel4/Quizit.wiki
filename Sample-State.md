```js

{ 
 entities: {
    users: { 
       1: {
         id: 1,   
      email: "lknope@pawnee.gov", 
   username: "lknope", 
   authoredQuizIds: [1,3,4,6,7], 
   likedQuizIds: [2,8,4],
quizSubmissionIds: [2,7,3]
      }
     }
  quizzes: {
       2: {
         id: 2, 
         title: "Pawnee History", 
       authorId: 1,
    questionIds: [8,9,10,11,12,13,14]
          }
       4: { 
         id: 4, 
        title: "Previous Mouse Rat names", 
     authorId: 3,
    questionIds: [20,21,22,23,24,25,26]
        }
    } 
   questions: {
       2: {
         id: 2, 
       body: Who was the first Mayor of Pawnee?, 
   time_allotted: 30
     
         }
   }
   quizSubmissions: {
        1: {
          id: 1, 
        user_id: 3, 
     quiz_id: 2, 
    questionResponseIds: [2, 5, 7, 8]
        }
    }
   answers: {
          24: {
          id: 24, 
        body: Nothing Rhymes With Orange, 
     correct: true
            }
         35: {
         id: 35, 
       body: Eagleton,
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
 



    

    



   





