# Welcome to the date-picker wiki!
###  Usage

````
// get singleton instance
var datePicker : DatePicker = DatePicker.sharedInstance();

// listen user cancel date select event
datePicker.addEventListener(DatePickerEvent.CANCEL, datePickerCancelListener);

// listen date selected
datePicker.addEventListener(DatePickerEvent.SELECT, datePickerSelectedListener);

//define mode DATE, TIME (ALL PLATAFORMS)
//DATE_AND_TIME (IOS ONLY)
datePicker.mode = DatePickerMode.DATE;

// define start date
datePicker.date = new Date();

//open
datePicker.open();

// handlers

private function datePickerSelectedListener(event : DatePickerEvent) : void {
     trace('selected date:' + event.date);
}

private function datePickerCancelListener(event : DatePickerEvent) : void {
	trace('dispose me')
}

````


### Update your manifest.xml file

````
<extensions>
    <extensionID>com.github.airext.DatePicker</extensionID>
</extensions>
````