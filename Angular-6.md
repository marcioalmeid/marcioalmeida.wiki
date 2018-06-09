## https://stackblitz.com/@marcioalmeid

# Introduction

Angular is based on components, directives, services like for example:

app.component.ts— the component class code, written in TypeScript.

app.component.html— the component template, written in HTML.

app.component.css— the component's private CSS styles.


# Installation 

Installing angular to create a project (https://cli.angular.io)

## Install node.js
curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash 
sudo apt-get install -y nodejs

npm (north package manager), already comes with node.js

## Install angular
angular cli (-g = globally )

sudo npm install -g @angular/cli

### verify version
ng -v  (To see version of the Angular)

## Create project
ng new my-infinity-app

cd my-infinity-app

## Start the server public access 
start server | specify the port |  allow public access | avoid the error Invalid Host header
 ng serve --port 4200 --host 0.0.0.0 --disable-host-check

***

# Create application angular 6

## Create new components
ng generate component heroes

Note: This command generate four files:

* heroes.component.ts

`
import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'app-heroes',

  templateUrl: './heroes.component.html',

  styleUrls: ['./heroes.component.css']
})

export class HeroesComponent implements OnInit {

  constructor() { }

  ngOnInit() {
  }

// INCLUDE your properties here

  hero: Hero = {
    id: 1,
    name: 'Windstorm'
  };


}
`
1. **selector**— match the element html by name
2. **templateUrl**— the location of the component's template file.
3. **styleUrls**— the location of the component's private CSS styles.
4. **ngOnInit** - If you need start with some logic before 
5. **export** - it is necessary to export the class to be used elsewhere (**import**)
* heroes.component.css  
* heroes.component.spec.ts

* heroes.component.html 
![component html](http://marcioalmeidamendes.ml/images/angular.component.html.png)
## Add properties variables component.hmtl to show

**{{hero}} **


## Last step to do is add the HeroesComponent by including the app-heroes element in _**src/app/app.component.html**_

<app-heroes></app-heroes>

## Create Class 

_src/app/hero.ts_

export class Hero {
  id: number;
  name: string;
}

## Create the instance
heroes/heroes.component.ts
...  
 hero: Hero = {
    id: 1,
    name: 'Windstorm'
  };

## View: heroes/heroes.component.htm

<h2>{{ hero.name }} Details</h2>

<div><span>id: </span>{{hero.id}}</div>

<div><span>name: </span>{{hero.name}}</div>

## Binding

**src/app/heroes/heroes.component.html**
<div>
    <label>name:
      <input [(ngModel)]="hero.name" placeholder="name">
    </label>
</div>

## Add module in AppModule src/app/app.module.ts 

import { FormsModule } from '@angular/forms';

list of external modules that the app needs.

imports: [

  BrowserModule,

  **FormsModule**

],


# Declare HeroesComponent
Every component must be declared in exactly one NgModule.

 **src/app/app.module.ts**

import { HeroesComponent } from './heroes/heroes.component';

## Create List

Create a file called mock-heroes.ts in the src/app/ 

**src/app/mock-heroes.ts**

import { Hero } from './hero';

export const HEROES: Hero[] = [
  { id: 11, name: 'Mr. Nice' },
  { id: 12, name: 'Narco' },
  { id: 13, name: 'Bombasto' },
  { id: 14, name: 'Celeritas' },
  { id: 15, name: 'Magneta' },
  { id: 16, name: 'RubberMan' },
  { id: 17, name: 'Dynama' },
  { id: 18, name: 'Dr IQ' },
  { id: 19, name: 'Magma' },
  { id: 20, name: 'Tornado' }
];

## TS  Display heroes 
src/app/heroes/heroes.component.ts

import { HEROES } from '../mock-heroes';

## Create the property
heroes = HEROES

## HTML
<h2>My Heroes</h2>
<ul class="heroes">
  <li>
    <span class="badge">{{hero.id}}</span> {{hero.name}}
  </li>
</ul>

**Detail Components

split up large components into smaller sub-components, each focused on a specific task or workflow

HeroDetailComponent 

**ng generate component hero-detail**
this command generates the files for hero-detail and add the HeroDetailComponent  in the AppModule file


## Add import in the hero-detail.component.ts

  import { Component, OnInit, Input } from '@angular/core';

## Add the property input inside the **constructor** hero-detail.component.ts
  @Input() hero: Hero;

## Binding heroes.component.html (HeroDetail binding)

<app-hero-detail [hero]="selectedHero"></app-hero-detail>
 
# Services



## References:

https://angular.io/tutorial/toh-pt1

https://www.youtube.com/watch?v=cdlbFEsAGXo&list=PLz5rnvLVJX5VQZdTz4MTE52aKto-MoPwB

