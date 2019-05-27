POST  http://localhost:8080/social/users 


{
  
    "name": "Matias",
    "avatar": "/assets/images/user1.png",
    "fechanac": "1975-01-26"
   
}

POST http://localhost:8080/social/post

{
  
    "idUser": 2,
    "inputPost": {"title": "Iphone X - ¿Conviene? ", "review": "No es un equipo confiable, falla la bateria." }
   
   
}


POST http://localhost:8080/social/comment

{
  
    "idUser": 4,
    "idPost" : 8,
    "comment": "Para mi Google!  " 
   
   
}