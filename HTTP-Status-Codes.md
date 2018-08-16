# What are HTTP status code
Http status code are standardized code to inform about the state of the request. They are splitted in 4 categories : 
1. Info (1xx)
1. Success (2xx)
1. Redirection (3xx)
1. Client (4xx)
1. Server (5xx)

See them all on [httpstatuses.com](https://httpstatuses.com/)

# Using status codes in dotnet core 2
In your API, all your controller have to inherit from the ```Controller``` class that also inherit from the abstract ```ControllerBase``` class. (see aspnet core source file [ControllerBase.cs](https://github.com/aspnet/Mvc/blob/release/2.2/src/Microsoft.AspNetCore.Mvc.Core/ControllerBase.cs) )

The ControllerBase already contains all you need to return automatically the status codes from the given methods like ```Ok(...)```, ```BadRequest(...)```, ```NotFound(...)```, etc.
ex: 
```
[HttpGet]
        [Route("{id}")]
        public IActionResult GetUser(Guid id)
        {
            if (id == Guid.Empty)
            {
                return this.BadRequest();
            }

            if (!this.UsersServices.UserExists(id))
            {
                return this.NotFound($"User with id {id} not found");
            }

            var user = this.UsersServices.GetUserById(id);
            var userDto = Mapper.Map<UserDto>(user);
            return this.Ok(userDto);
        }
```