**Refactoring strategies:**

-Return early from functions

-Cache variables so functions can be read like sentences:

-Check for Web APIs before implementing your own functionality

-It's important to get your code right the first time because in many businesses there isn't much value in refactoring


**Promise.all():**

-Promise.all takes an array of promises and returns a new promise

-The new promise resolves when all listed promises are settled and the array of their results becomes its result

-If any of the promises is rejected, the promise returned by Promise.all immediately rejects with that error