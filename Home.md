Welcome to the instruments wiki!

Users:
//GET
getAllUsers:  http://localhost:5000/api/v1/users
getOneUsers:  http://localhost:5000/api/v1/users//:id

//POST
createUser: http://localhost:5000/api/v1/users
req.body
IUser {
  firstName: string;
  lastName: string;
  userName: string;
  password: string;
  email: string;
  phoneNumber: string;
  role?: USER_ROLE;
  address?: string;
  creditCardData?: string;
}


//PATCH
editUser: http://localhost:5000/api/v1/users
req.body
{
  _id: string
  firstName: string;
  lastName: string;
  userName: string;
  password: string;
  email: string;
  phoneNumber: string;
  role?: USER_ROLE;
  address?: string;
  creditCardData?: string;
}


//DELETE
deleteUser: http://localhost:5000/api/v1/users/deleteuser/:id


------------------------------------------------------------------------------------------------------------------------------------------------
Auth:

//POST
login:  http://localhost:5000/api/v1/auth/login
req.body
{
  email: string;
  password: string;
}


register:  http://localhost:5000/api/v1/auth/register
req.body
{
  _id: string
  firstName: string;
  lastName: string;
  userName: string;
  password: string;
  email: string;
  phoneNumber: string;
  role?: USER_ROLE;
  address?: string;
  creditCardData?: string;
}
------------------------------------------------------------------------------------------------------------------------------------------------
Product:
http://localhost:5000/api/v1/products









