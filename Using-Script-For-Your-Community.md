# Using Script For Your Community
Most of the code for the script is stored above the section... do not modify code below this section.

* /*
* !
* ! Start of the code that runs the logic, do not change below unless you know what you're doing!
* !
* */

# What to change...
* You **NEED** to modify top lines in bm-toolkit-desktop.min.js (@updateURL, @downloadURL, @author) to match yourself and your Github location.
* You **NEED** to change version EACH time you update the script, this what causes automatic by Tampermonkey and the Github action. Automatic updates may take 6-24 hours to get pushed to everyone (by default). People can force updates by changing their settings or clicking "check for update".
> The script should now run, but will require manual fine tuning to match your community...
* You SHOULD update rest of sections and fill it out to meet needs of your community and triggers you deploy in your ORG. 
* You SHOULD include name of all your admins as they appear on BM. Note: Some games like Squad do not display clan tags reliably.

# Warnings
* Never tell people to edit the script themselves, this causes Tampermonkey to stop auto updating. The script must be FULLY deleted, then re-added. You can tell if script is not  
* Never give Github access to untrusted users, consider 2FA requirements for devs and enforce proper security as some level of responsibility comes with pushing untrusted JavaScript to people! If you're user of this script, only use this script if you trust the person giving it to you or capable of reading it. The script only targets the website "Battlemetrics.com" in its scope by design (found at top of the script) and the "code.js" is publicly accessible in this repo to compare against your own community if needed.  