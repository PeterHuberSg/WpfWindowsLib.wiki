# Base WPF Window functionality for data entry

Eliminate a lot of boiler plate code needed for data entry windows. The controls verify user input (numbers, email address, phone number, ...) and inform the host window if any data has changed, i.e. saving is needed before the user can close the window. The user can only save the data, once all required data is entered. One gets most of that functionality by just placing the controls on the window.

# Introduction

In most programs there are some windows where the user has to enter some data. Once he has entered all required data, he can save it. If he has changed some data but not saved yet, he needs to be alerted that he might lose some data when he closes the window. Wouldn't it be nice if all that functionality gets added automatically to all your windows without you programming much ?

My WpfWindowsLib provides this functionality and this article describes its functionality and how to use it.

# User experience

![](https://github.com/PeterHuberSg/WpfWindowsLib/blob/master/CheckedControlSample.png)



