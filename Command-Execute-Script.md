#Supported scripts
----------

## Simulate input
Script starting with "input:" prefix supports following commands:
- **`ctrl_click`** - simulate pressing key combo ctrl+click.  
   Arguments:
   - *`element`* - element on element on which simulated
- **`brc_click`** - simulate pressing click to element center (by bounding rectangle).  
   Arguments:
   - *`element`* - element on element on which simulated

**Examples**
```python
element = self.driver.find_element_by_id("ClickedElement")
self.driver.execute_script("input: ctrl_click", element)
```

## Use UI Automation Patterns on element
Script starting with "automation:" prefix supports following **commands**:
- **`ValuePattern.SetValue`** - sets property on element to specified value.
   Arguments:
   - *`element`* - element on wich attribute will be set
   - *`value`* - value to be set
- **`ScrollItemPattern.ScrollIntoView`** and shorthand **`ScrollIntoView`** - scroll given element into view.  
   Arguments:
   - *`element`* - element to show. If element supports [`ScrollItemPattern`](https://docs.microsoft.com/ru-ru/dotnet/api/system.windows.automation.scrollitempattern?view=windowsdesktop-6.0) pattern this is only required argument
   - *`scrollableParentElement`* - parent element which supports [`ScrollPattern`](https://docs.microsoft.com/ru-ru/dotnet/api/system.windows.automation.scrollpattern?view=windowsdesktop-6.0) pattern.
- **`SelectionItemPattern.Select`** - select element which supports [`SelectionItemPattern`](https://docs.microsoft.com/ru-ru/dotnet/api/system.windows.automation.selectionitempattern?view=windowsdesktop-6.0) pattern.  
   Arguments:
   - *`element`* - element which supports [`SelectionItemPattern`](https://docs.microsoft.com/ru-ru/dotnet/api/system.windows.automation.selectionitempattern?view=windowsdesktop-6.0) pattern.
- **`ExpandCollapsePattern.Expand`** - expands or collapses given element.  
   Arguments:
   - *`element`* - element which supports [`ExpandCollapsePattern`](https://docs.microsoft.com/ru-ru/dotnet/api/system.windows.automation.expandcollapsepattern?view=windowsdesktop-6.0) pattern.
   - *`expandMode`* - optional boolean value (default is `true`) indicating what operation mode:  
      - `true` (*default*) - expand element
      - `false` - collapse element
- **`SetFocus`** - sets focus on given element.  
   Arguments:
   - *`element`* - element which supports setting focus on it (ex.: button, textbox, etc.).

**Examples**
```python
date_time_picker = self.driver.find_element_by_id("DateTimePicker")
self.driver.execute_script("automation: ValuePattern.SetValue", date_time_picker, "29.06.15 05:00")
```