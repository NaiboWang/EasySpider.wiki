To get data from the web page, the first step we need to do is to "Select" element on the web page. After the element is selected, then we can define subsequent operations based on it.

There are some concepts regarding with element selection.

## Waiting Element

The *Waiting Element* refers to the element prepared to be selected. Just move the mouse pointer on the web page, we will see one element is marked with light-purple background, which means the element is waiting to be selected currently:

![image](https://user-images.githubusercontent.com/30287768/218410891-bc5335b4-a727-4be1-967d-fe84815922a7.png)


## Select Element

When you want to select one element, just **right-click** your mouse or press **F7** on the keyboard to select the element, which will be marked with bright-blue background:

![image](https://user-images.githubusercontent.com/30287768/218411479-b08a79f6-4f60-49f4-bf62-aa93755d41b2.png)

## Operation Toolbox

After the element is selected, you will see many options on the **Operation Toolbox**, which can be dragged freely:

![image](https://user-images.githubusercontent.com/30287768/218411814-975f1348-9fad-492a-920d-974f72a1c7b6.png)

## Deselect Element

If you want to cancel the current selection, click the **Deselect** button on the toolbox to deselect **all** selected elements:

![image](https://user-images.githubusercontent.com/30287768/218412358-dca35a6d-7d5a-4643-8816-9f75fc79d438.png)

## Expand Path

Sometimes you may want to select an element, but what is actually selected is its child element. E.g., the real XPath of the element you want to select is: */html/body/div/a*, but the XPath of actually selected element is: */html/body/div/a/span*, and you cannot actually select the "a" tag because it don't actually have a width or height. Here, you need to click the **Expand Path** button on the toolbox to expand the XPath of current selected element to its parent element:

![image](https://user-images.githubusercontent.com/30287768/218413851-e3ac0efe-c938-4f84-bbfe-2057e295a775.png)

And the selection area will also be marked:

![image](https://user-images.githubusercontent.com/30287768/218414186-cfcd6902-aa87-4efd-91ed-4aa164f7516d.png)

   