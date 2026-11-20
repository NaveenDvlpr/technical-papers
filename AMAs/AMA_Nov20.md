# AMA - Nov-20-2026
#### Anoop Vantagodi: What is the difference between inline CSS and external CSS?
* Inline CSS is specified in the HTML element
* External CSS is to write CSS in a separate file and importing it using link element.
#### Kiran B L: what does len() do if we use it in dictionary
* It returns the total number of key-value pairs in the dictionary in O(1) time.
```python
my_dict = {
    "game": "Call Of Duty II",
    "size": "4.2GB",
    "type": "Story",
    "levels": 45
}
print(len(my_dict))
# Output: 4
```
#### Kummari Amaresh: how to create a button in html
* We can create button using button element. We can specify the name of the button in between the opening and closing tag. The value of the attribute type defines the behaviour of the button.
```HTML
<button type="submit">button1</button>
<button type="button">button2</button>
```
#### Kuppireddy Sivashankara Reddy: how to open vscode from cli?
* VS Code 
```bash 
code . 
```
* ZED Editor
```bash
zed .
```
#### Manish Nalumachu: what is threading and can we use threading in python?
* A thread is a lightweight unit of execution within a process. Multiple threads can execute concurrently and share the process's memory. 
* Python supports threading using the threading module.

#### Masarpu Jyothish: List some built-in functions of timestamp
* Some commonly used PostgreSQL date/time functions and operations are EXTRACT(), DATE_TRUNC(), and type casting to DATE.
```bash
EXTRACT(YEAR FROM timestamp_name)
DATE_TRUNC('month', timestamp_name)
timestamp_name::DATE
```
#### Mohd Saad Shaikh: What is the difference between block and inline elements
* Block-level elements generally start on a new line and occupy the available width by default, such as \<div>, \<p>, and \<h1>.
* Inline elements generally flow within the same line and occupy only the space their content requires, such as \<span> and \<b>.
#### Mudrakola Sai Pavan: can I use "rank" without using "over"
* No, in standard SQL we cannot use the RANK() window function without an OVER clause because OVER defines the window frame and sorting order required to calculate rankings.

#### Neha Sunil Magadum: What is tag in html and list some tags
A tag is used to create HTML elements. We create an element using opening and closing tags. Few elements are created using self closing tags.

#### Palepu Veerababu: Why java is preferred in large scale applications?
* Fastness
* Efficient multi-threading
* Robust compile-time error checking

#### Parameswaran R: What is normalization in sql?
* Normalization is the process of organizing data into related tables to reduce data redundancy and improve data integrity.

#### Pavan Kumar: How do we throw exception in python
* using ```raise``` keyword.

#### Raghu B S: List some selector types
* Type selectors
* Class selectors
* ID selectors

#### Shakthivel: what is the use of <!DOCTYPE>
* To mention the HTML version we are using.

#### Sunkara Prasanth: What is meta tag
* Meta tags provide metadata about an HTML document, such as character encoding, viewport settings, description, and other information used by browsers and search engines.

#### Varad Rajesh Barbhai: What is three way handshake
The TCP three-way handshake is the three-step process used by the Transmission Control Protocol to establish a reliable, connection-oriented session between client and server.
1. SYN — Client sends a SYN packet to initiate a connection.
2. SYN-ACK — Server acknowledges the client's SYN and sends its own SYN.
3. ACK — Client acknowledges the server's SYN.
