
# Using This Script For Your Organization
- Fork this project, modify lines in bm-toolkit-desktop.min.js (@updateURL, @downloadURL, @author) to match yourself and your github location. 
- This repo includes a GitHub Action that automatically minifies code.js to code.min.js, then replaces line 17 in bm-toolkit-desktop.min.js with the minified code. It also extracts the CONST version = "value" from code.js and updates the version header in bm-toolkit-desktop.min.js to trigger script updates. 
- .... As such you should only need to modify code.js and it should just do everything. If you change bm-toolkit-desktop.min.js by itself you may need to tick the version up in code.js for github action to activate. 
- Important: Never instruct users to "edit" their scripts in Tampermonkey, as this breaks auto-updating and leads to outdated versions. Edited scripts must be deleted and re-created for auto-updating to work again.
- Warning: If you fork this for your ORG, be wary of who you give github access to. Tampermonkey scripts can become js malware in wrong hands. 

## Documentation
- This project works off grabbing content based on their class, then applying colors based on conditions of what is contained in the piece of code selected. There is strong potential for code to change and classes to become renamed and this will break the code's ability to run. Using inspect elements you can track down and update classes so they're selected. 
- The code.js is broken down into parts, top part of things you can change and bottom area where code itself is. It's designed to be customizable, changing code below the warning line may break things.
- A small number of elements, like tags, are unique to the user and can't be captured with classes alone and thus not included.
- All processing is done locally by the browser and Javascript selectors/styling, besides for https://communitybanlist.com/ API player lookup.
- The code was completely rewritten to fix a long-standing Cloudflare reload loop issue. The problem was caused by missing elements at runtime, and the solution involved using Async/Await and MutationObservers. For the MutationObservers to trigger the code once the page fully loads. However, this fix caused the code to run too often on each update, to improve stability and limit execution the "updateRate" and Async/Await was implemented and caps rate of changes to something reasonable. 
- Do not put GM_AddStyles in a loop, this has nasty bug where it creates endless divs. As such, this part only executes once on page load. 
- Do not use @ symbol anywhere in the code, it is reserved for the github action. 

## Known Issues
- Occasionally, BM may omit new log entries while scrolling or during spam events. This issue occurs even without the script, so if you're missing logs, simply reload the page to resync with the server.
- Userscripts are not perfect, but reloading the page typically resolves most issues. The script works correctly in 98% of cases.
- Text may crowd itself in some elements when resizing the window, this seems to be a BM issue sometimes and refreshing redraws the elements and fixes it. 