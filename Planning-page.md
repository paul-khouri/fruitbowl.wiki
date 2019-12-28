Welcome to the fruitbowl wiki!
<h1> Heading </h1>
<img class="imgSizer" src="https://raw.githubusercontent.com/paul-khouri/fruitbowl/master/images/GeneralPlanning-Structure-plan.png">

#  Component testing

## Adding fruit

pseudo code

```
create list fruit_bowl= [ ["apples, 2], ["oranges , 3 ],... ]

define function add_fruit(L) takes m x [string,integer] list
print out list with item numbers
input: item to edit?
input: how many apples would you like to add
add apples to the value
return None
```

<a href="https://github.com/paul-khouri/fruitbowl/projects/2"> Adding fruit component planning board </a>



### completed code block(you should not put in a completed code block, just snippets if they contribute)

```python
amy_fruit_bowl = [
        ["Apples", 5],
        ["Pears", 7],
        ["Mangoes", 2],
        ["Kiwi Fruit", 9],
        ["Peasches", 3]
        ]

def add_fruit(L):
    """print list with item numbers
      get user quantity and add to list
      Argument:
      L -- 2 dimensional list  m x [string, integer]
      """
    header ="{:^12}{:30}{:2}".format("Item #", "Fruit", "Quantity")
    print(header)
    for i in range(0,len(L)):
        row = "{:^12}{:30}{:2}".format(i, L[i][0], L[i][1])
        print(row)
    message = "Please choose an item number to add fruit to?   "
    # must have full integer validation
    user_choice = int(input(message))
    message = "How many {} would you like to add?   ".format(L[user_choice][0])
    user_number = int(input(message))
    L[user_choice][1] += user_number
    confirmation_message = "You now have {} {} in the fruit bowl".format(L[user_choice][1], L[user_choice][0])
    print(confirmation_message)


add_fruit(amy_fruit_bowl)

```

### Testing Reflection

### Testing Evidence

<img class="imgSizer" src="https://raw.githubusercontent.com/paul-khouri/fruitbowl/master/images/adding_screen_shot.jpg">

