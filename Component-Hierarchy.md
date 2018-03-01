# Component Hierarchy
## General
> App
>> Header Bar
>> Left Side Bar (available everywhere after log-in)

## Session Form
> SessionFormContainer
>> SessionForm

## Dashboard
> OutstandingOwesList
>> OwesItem
>> "Add a bill" and "Settle up" button 

![](https://i.imgur.com/uVHbdYH.png)

## Friend Interaction Show Page
> ShowPageContainer
>> OutstandingOwesList
>>> OwesItem

## Pay Form
> CreateOwesContainer
>> OwesForm
