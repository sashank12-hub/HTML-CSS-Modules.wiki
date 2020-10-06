<div container>
  <div class ="row text-center">
    <label>Username</label>
    <input type ="text" class="form-control"[(ngModel)]="username">
    <p *ngIf="buttonclicked">{{username}}</p></div></div>
    <!--<button type="button" class ="btn btn-primary"></button>-->
      <button type="button" class="btn btn-success"[disabled]="username===''" (click)="buttonclicked=true ">Success</button>
      <button type="button" class="btn btn-danger"[disabled]="username===''" (click)="username='' ">erset</button>

import { Component, VERSION } from '@angular/core';


@Component({
  selector: 'my-app',
  templateUrl: './app.component.html',
  styleUrls: [ './app.component.css' ]
})
export class AppComponent  {
  buttonclicked=false;
  name = 'Angular ' + VERSION.major;
  username='';

}databinding,eventbinding,propertybinding,============------------------------------------------------------





