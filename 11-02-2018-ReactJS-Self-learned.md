11/02/2018 ReactJS Self-learned

# Homebrew

`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

`brew install node` //After install node, we will get a package management tool npm

# Node and npm

`npm install -g npm`

`brew install yarn` 

//Install yarn, we will have another package management tool (Warning: Sometime npm and yarn will have some conflicts, but mostly they work fine.)

`yarn global add create-react-app`

`yarn global add webpack`

`yarn global add webpack-dev-server`

Or

`npm install webpack-dev-server --save-dev` 

//Note: While you can install and run webpack-dev-server globally, we recommend installing it locally. webpack-dev-server will always use a local installation over a global one.

`create-react-app test`

`npm run eject`

`npm run build`

# Server start
`python -m SimpleHTTPServer 8000`
Or
`npm start`

# JSX javascript (Pre-Reading)
[JSX javascript](http://buildwithreact.com/tutorial/jsx)

# From Angular
`Ang views/home.html`

`<form data-ng-submit="searchPokemon()">`

      Enter Pokemon Name or National Pokedex number:

`     <input type="text" ng-model="pokemonName" name="pokemonName" required/>`

`     <input type="submit" id="submit" value="Search"/>`

`</form>`

`<p ng-bind="errorResponse"></p>`

# Replaced by React

`<form onSubmit={this.searchPokemon}>`

       Enter Pokemon Name or National Pokedex number:

`      <input type="text" name="pokemonName" onChange={this.pokemonNameOnChange} required/>`

`      <input type="submit" id="submit" value="Search"/>`

`</form>`

`      <p>Name: {this.state.name}</p>`

`      <p>{this.state.err}</p>`

# Create Constructor and Two Functions

constructor():
* Call parent class's constructor:
`super()`

2 variables:
 -  text (String)
 -  name (String)

pokemonNameOnChange():
* A function of setState.

searchPokemon():
* A function of submitting id and fetch the result.
* A function needs an error handler, throw and catch

` constructor(){
  }`

`  pokemonNameOnChange(event) {
    this.setState({text: event.target.value});
  }`
  
`  searchPokemon(event){    
  }`

# Promise

[Promise](https://www.fullstackreact.com/30-days-of-react/day-15/)

> As defined by the Mozilla, a Promise object is used for handling asynchronous computations which has some important guarantees that are difficult to handle with the callback method.

`function getPokemonResult(idOrName){`
        
        // in Angular
        var deferred =$q.defer();

        $http({
            method : "get",
            url : "https://pokeapi.co/api/v2/pokemon/" + idOrName
        }).
        then(function(result){
            deferred.resolve(result.data);
        }, function(response){
            console.log(response);
            deferred.reject(response);
        });

        return deferred.promise;
    };

# CLI git
`git init`

`git status`

`git add .`

`git status`

`git commit -m "Rework from Angular to React."`

`git remote add origin https://github.com/tomz12321/Pokedex-react.git`

`git push -u origin master`

# React Router (Post-Reading)
[React Router](https://github.com/ReactTraining/react-router)