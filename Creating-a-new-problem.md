Upon clicking the "New Problem" in the main problem list you should be given a view similar to this. 

![image](https://user-images.githubusercontent.com/32966690/231928768-9198ee62-39ad-416f-b61f-6f2236b11399.png)

## Field Explanations 

Here are some basic explanations of what each text field does.

### Title

The title of the problem

### Description

The description supports markdown as well as LaTeX formatting with $$.

### Custom Publish Time

If you check this box, a datetime selector will appear that allows you to set the exact time the problem will become visible to non-officers.

### Competition

Using this selector, you can associate the problem with a given competition.

### Template

This is the C++ source code a user will see when first navigating to a problem on the website.

### Tests

This is the C++ source code that is used as a verifier, both for generating outputs for tests and running custom input against.

## Setting Parameters

In order to set the parameters of your function, you have to go through a somewhat convoluted procedure. Sorry, but I can't be bothered to make something more usable since only a half dozen people on the planet are ever going to use this function.

### Data Types

The website works by directly injecting various C++ data types into memory, preventing any fuel from being consumed in the process. This is necessary for the precise timing we enjoy on the site. However, this means we are somewhat limited with the data types we can use as function parameters (note, pass by reference is irrelevant): 

|Container Type|Data Type|C++ Equivalent                            |
|--------------|---------|------------------------------------------|
|Grid          |Int      |`vector<vector<int>>`                     |
|Graph         |Int      |`vector<vector<int>>` (adjacency list)    |
|List          |Int      |`vector<int>`                             |
|Single        |Int      |`int`                                     |
|Grid          |Long     |`vector<vector<int64_t>>`                 |
|Graph         |Long     |`vector<vector<int64_t>>` (adjacency list)|
|List          |Long     |`vector<int64_t>`                         |
|Single        |Long     |`int64_t`                                 |
|Grid          |Float    |`vector<vector<float>>`                   |
|Graph         |Float    |`vector<vector<float>>` (adjacency list)  |
|List          |Float    |`vector<float>`                           |
|Single        |Float    |`float`                                   |
|Grid          |Double   |`vector<vector<double>>`                  |
|Graph         |Double   |`vector<vector<double>>` (adjacency list) |
|List          |Double   |`vector<double>`                          |
|Single        |Double   |`double`                                  |
|Grid          |String   |`vector<vector<string>>`                  |
|Graph         |String   |`vector<vector<string>>` (adjacency list) |
|List          |String   |`vector<string>`                          |
|Single        |String   |`string`                                  |
|Grid          |Char     |`vector<vector<char>>`                    |
|Graph         |Char     |`vector<vector<char>>` (adjacency list)   |
|List          |Char     |`vector<char>`                            |
|Single        |Char     |`char`                                    |

### Setting Output Parameter

To set the output parameter, you simply press the "output" button after setting your desired data type using the dropdown.

### Setting Input Parameters

Similarly, you can add input parameters by pressing the "Add" button. The parameters are inserted into the function in the order they appear in the list. For example, if you had this function signature:

`int foo(int, vector<int>)`

Your input parameters should appear as:

1. 
   - Container: Single
   - Data Type: Int
2. 
   - Container: List
   - Data Type: Int

### CAVEATS

- If you make any changes to your function parameters or your function name, you must remove and then re-add any and all existing tests.
- Using input parameters as output via pass-by-reference is supported.

## Creating Tests

Clicking the "Add" button adds a new test to the list of tests. It will be pre-populated with input fields depending on the input parameters you set. However, the output parameter will always appear as a single Int until you press the "Populate" button which runs your tests against the C++ code you provided in the editor to the left.

![image](https://user-images.githubusercontent.com/32966690/231933711-419ffbf3-fce7-4610-a266-00a75f25b934.png)

The input format for the tests is just the equivalent JSON serialization of the C++ representation mentioned in the table above. So if you wanted to set an Int List with the values `1 2 3`, you would input `[1, 2, 3]`. The input will be green if what you have entered is a valid format.

### A note on writing tests

Because this input format is different than what you will find from online sources with existing tests, you will likely have to write a program to parse the "`std::cin`-friendly" input into a JSON representation. This can typically be accomplished using a small Python script using the `json.dumps()` function.

### A note on large tests

Due to a limitation in how the site is currently implemented, incredibly large tests are not currently supported on the website. The UI will start to lag and become increasingly unresponsive. But with the way fuel calculations work, this should not be a major issue when it comes to limiting solutions to be within asymptotic bounds.

## Setting Fuel

When you click the "Populate" button, the tests are automatically set with a fuel cap equal to the amount of fuel your provided solution used. Because the provided solution might do some things more efficiently than another valid solution, it is best practice to set a "fuel multiplier" which is a constant multiplier that's applied to each of the tests to make the runtime more forgiving. Use your best judgment when setting this multiplier.

## Submitting

You just click the submit button.
