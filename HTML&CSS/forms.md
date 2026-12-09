# Forms and Inputs

Getting data from the user or sending the data as per the user request can be very crucial in a web page. Forms enables us in accepting data from the user. Forms can have multiple input elements.

We create in a web page by using the form element. The input fields in the form are the content of a form. Form has mainly two attributes.
* action --> On submission of the form. Action attribute specifies where the data has to be sent. Usually it has the URL of the server.
* method --> The method attribute specifies the type of request. We primarily have two types of request(get and post). A get request appends the data to the URL in action. Whereas, a post request adds the data to the HTTP request body. We cannot directly see the form data in the submission URL when we use post method.
* enctype --> Specifies the type of encryption.

```HTML
<form action="results.html" method="GET" enctype="multipart/form-data">
    
</form>
```

### Input
The input element is a very versatile element. It has mulitiple types. Each type has its specific attributes. The common attributes will be name, id, value. Input is an self closing element and it is an inline element. So, to provide proper indentation we use div to wrap it along with a label. We can keep the input element as content of the label as well.

Important attributes:
* required --> says this input field is required
* name --> name of the input field. A label with for="name" refers to this input element. The form stores the key as name
* id --> id of the element
* value --> Used to specify the default value
* placeholder --> This is applicable to input elements from which we expect text data. It gives a temporary text in the input field. When the input field is active it will not be displayed.
* min --> Minimum value the input can accept
* max --> Maximum value the input can accept

#### Text input
The input type **text** creates a text field in the form. Usually used to collect shorter text(like names) from the user.

```HTML
<div>
    <label for="name">Name: </label>
    <input type="text" name="name" id="name" placeholder="enter ur name" required>
</div>
```

#### Email input
It is almost like text input but it does basic data validation for an email address.
```HTML
    <div>
        <label for="email">Email:</label>
        <input type="email" name="email" id="email" required>
    </div>
```

#### Number input
It accepts only numeric input. We can specify the min and max values. When the element is active it gives two arrow buttons on the right edge. Clicking on them will increment or decrement the value by a step. The step is one by default.
```HTML
    <div>
        <label for="age">Age</label>
        <input type="number" min=1 max=100 step=5>
    </div>
```        

#### Date input
It provides a text field to input date or a calendar to manually select the date. Used to collect important dates from the user. It can have minimum and maximum values as well.
```HTML
    <div>
        <label for="data">BirthDate:</label>
        <input type="date" name="date" id="date" min="1890-01-01">
    </div>
```

#### Checkbox
The checkbox provides the user to select multiple values. It is used to collect data like languages the user knows. The name attribute is used to group the checkbox.
```HTML
    <div>
        Favorite food
        <div>
            <label for="banana">Banana</label>
            <input type="checkbox" name="banana" id="banana">
        </div>
    </div>
        <div>
            <label for="grapes">Banana</label>
            <input type="checkbox" name="grapes" id="grapes">
        </div>
    </div>
```

#### Input radio
The radio input field are used to collect a data point from multiple data values which is user specific. Like gender, above 18 or not. 

```HTML
    <div>
        Gender
        <div>
            <label for="male">Male</label>
            <input type="radio" name="gender" id="male" value="male">
        </div>
        <div>
            <label for="male">Female</label>
            <input type="radio" name="gender" id="female" value="female">
        </div>
    </div>
```    
#### Select element
The select element is used to collect a single or multiple values from a user. It is almost like a list of checkboxes but here we only give input field where the user can scroll and select the values. We use option element for each select item.
```HTML
    <div>
        <label for="country">Country</label>
        <select>
            <option value="india">India</option>
            <option value="usa">USA</option>
        </select>
    </div>
 ```

#### Text area
The text area element is used to collect large text input like bio, or feedback about an event or item.
```HTML
    <div>
        <label for="bio"></label>
        <textarea id="bio" name="bio"></textarea>
    </div>
```

#### File input
The file input element is used to collect files from the user.
```HTML
    <div>
        <label for="cv">Upload CV</label>
        <input type="file" name="cv" id="cv">
    </div>
```

#### Input password
The password input element is used to collect the password. By default it hides the user input showing as list of asterisks.
```HTML
    <div>
        <label>Password: </label>
        <input type="password" name="password" required>
    </div>
```    

#### Button element
The button element is used to submit the form when the user click on it but the type attribute should be submit. A reset type button resets all the data fields in the form.

```HTML
    <button type="reset">Reset</button>
    <button type="submit">Submit</button>
```
### References
[HTML&CSS - Shay Howe](https://learn.shayhowe.com/)
[MDN HTML](https://developer.mozilla.org/en-US/docs/Web/HTML)
