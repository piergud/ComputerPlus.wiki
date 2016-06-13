## Welcome to the Computer+ Wiki.

The wiki is still under construction. Stay tuned!


Note From Stealth22:
We're going to be updating this very soon. But if you want to get a head start on integrating your callouts, the process basically is...

- Add the ComputerPlus.dll as a reference to your project (don't include it with your release, however, as the feature should be optional; plus, we don't want too many versions of the DLL floating around)

- Use the technique outlined by Albo1125 in his API developer's guide to integrate the two plugin's together

- Use the ComputerPlusWrapper.cs example class (courtesy of Albo) when calling Computer+ functions
NOTE: You'll have to check if Computer+ is running first, otherwise LSPDFR will crash. Info on this coming soon, or the gist of it is in Albo's Traffic Policer API guide

- Create a CalloutData object (in the ComputerPlus.API namespace), and call Functions.CreateCallout, passing the data object as a parameter

- That's basically it. Please note, however, that as your callout progresses (and when it ends!), *you* are responsible for updating the status of your callout! The computer cannot track this on it's own, so you have to TELL it when the status changes! (Status = the ECallStatus enum....Dispatched, Unit_Responding, At_Scene, etc)

- In your CalloutNotAccepted() function, it is recommended that you call Functions.AssignCallToAIUnit(), so the call gets taken over by Computer+

- In your End() function, call ConcludeCallout!

- It is recommended that you create a base class (ex. CalloutBase) that inherits the LSPDFR Callout object, so much of the above functions can be taken care of. Each of your callout classes would then in turn, inherit your CalloutBase class. See Stealth22's Inheritance example on the LSPDFR-API GitHub.

Again, more details to be added soon!