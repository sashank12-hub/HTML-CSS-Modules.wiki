<div container>
  <div class ="row text-center">
    <label>Username</label>
    <input type ="text" class="form-control"[(ngModel)]="username">
    <p *ngIf="buttonclicked">{{username}}</p></div></div>
    <!--<button type="button" class ="btn btn-primary"></button>-->
      <button type="button" class="btn btn-success"[disabled]="username===''" (click)="buttonclicked=true ">Success</button>
      <button type="button" class="btn btn-danger"[disabled]="username===''" (click)="username='' ">reset</button>

<p [ngStyle]="{backgroundColor:getcolor()}">{{serverstaus}}is serverstatus</p>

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
  serverstaus=''
  constructor(){
    this.serverstaus=Math.random()>=0.5 ? 'online':'offline';
  }
  getcolor(){
    return  this.serverstaus=='online'? 'green':'red';
  }

}
in style.css ===@import url('https://unpkg.com/bootstrap@3.3.7/dist/css/bootstrap.min.css')
databinding,eventbinding,propertybinding,============------------------------------------------------------


-------------------------------------------------------------------------------------
--------------------------------------------------------------------------------------
---------------------------------------------------------------------------------------







