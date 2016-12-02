> What if I need to reset the time?

put your computer in GMT (UTC) time to make sure the clock functions correctly
remove the exclamation point from the inside of the if statement, so it reads if(RTC.isrunning())
upload the code to the arduino with the RTC attached
change the line back so it contains the exclamation point again, like if(!RTC.isrunning())
upload the code again
