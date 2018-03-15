**How many times you got the question from your customer “Can we adapt the app colors, fonts and styles to our Corporate Identity” ? **

During my Qliksense projects I went through this question several times. And my answer was always JEIN :-). This means in partly YES (through Extensions, Widget, Dimension Colors, Expressions…) and in partly NOT. The suggested alternative was to go for mashup solution, as there you have quite full control about all the UI elements (.css, .html, .js).

**Is there an alternative way? **

YES, there is! Qliksense provides a hidden capability which allows the customization of the app interface using Themes. Although[qliksense](https://tekslate.com/qlik-sense-training) themes are not officially documented and I think supported yet, they can be changed.

**What are themes?**

A theme consists basically of a .css and a .json file, where you can override all the standard .css classes and .json layout properties. This means you can change the default colors and fonts of all UI elements (.css classes) and even Chart default properties (.json file).

**Where themes are placed?**

On Qliksense Server themes are found here
C:\Program Files\Qlik\Sense\Client\themes\old
On Qliksense Desktop themes are found here
C:\Users\<your_user_id>\AppData\Local\Programs\Qlik\Sense\Client\themes\old