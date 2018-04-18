To extract the value from the Material Time Control use this example:

In somefile.component.ts file declare this code:

>valTimePicker: string;
>
>onTimeChange(val: any) {

>    console.log(val);

>    this.startTimePicker = val;

>  }

And then in the somefile.component.html file have this code:
`
<mat-form-field>
              <input matInput [matTimepicker]="someTimePicker" placeholder="Pick a Time">
              <mat-timepicker-toggle matSuffix [for]="someTimePicker"  (userTimeChange)="onTimeChange(endTimePicker.userTime)"></mat-timepicker-toggle>
              <mat-timepicker #someTimePickercolor="primary"></mat-timepicker>
            </mat-form-field>
`