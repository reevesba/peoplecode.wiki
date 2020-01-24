# Introduction
Developing scroll areas in fluid can be surprising. In classic, several row action buttons are provided by default. These include row insert, row delete, top, previous, row counter, next, bottom, find and view all. In contrast, fluid scroll areas only include row insert and row delete by default. According to a paper published by Oracle, scroll buttons are not yet supported in fluid scroll areas [1]. Many users rely on this functionality and would find the page to be less useful without it.

This wiki will discuss the development of some of these row action buttons/links and is meant to serve as a quick-start guide or reference. 

# Definitions
- Previous: Controls how a user can move to a previous row in the grid. Image is the default setting, and the Show Previous Row button is the default image. 
- Row Counter: Tracks the number of rows in the grid and in which row the cursor focuses. Text is the default setting, and, for example, 1-6 of 6 appears in the navigation bar if the grid has six rows.  
- View All: Enables the user to view all rows of data at once. Text is the default setting using View All as the Message Catalog entry. 
- Insert/Delete: Select to display Insert and Delete buttons on each grid row at runtime. The action buttons can appear on the left or right side of the scroll area. Click the properties button to open the Body Area Row Action Button Properties dialog box. 

# Classic Scroll Area Example
Figure 1 shows a setup page for CWU's field experience log. The purpose is to associate schools with school districts. Scroll level 0 shows the school district and the scroll area at level 1 shows the related schools. As you can see, this page is implemeted in the classic paradigm. 

<p align="center" style="font-weight:bold">
[[https://raw.githubusercontent.com/reevesba/peoplecode/master/fluid-scroll-areas/images/classic-scroll.png|alt=classicscroll]]
Figure 1: Classic page with scroll area.
</p>

The hightlighted row action buttons are provided by default. As demonstrated in figure 2, the same is not true when converting to the fluid user interface design. 

# Fluid Scroll Area Example
In order to demonstrate fluid scroll area development, the previous classic page example was converted to fluid. Classic to fluid conversion is out of scope for this article, but the general steps are as follows:

1. Create the fluid component
2. Create the fluid page and add to fluid component
3. Update PeopleCode references
4. Update or delete unsupported controls
5. Enable search page (I used a pivot grid in this example)
6. Adjust and finalize layout
7. Implement responsive and adaptive behaviors

Our new fluid page is shown in figure 2 after completing steps 1, 2, 3, and 5.

<p align="center">
[[https://raw.githubusercontent.com/reevesba/peoplecode/master/fluid-scroll-areas/images/fluid-scroll-initial.png|alt=fluidinit]]
**Figure 2: Fluid page after conversion from classic.**
</p>

As you can see, the scroll area doesn't appear how you would expect. The row actions buttons will need to be implemented by a developer.

## Implementing Fluid Scroll Area Controls
As is the case with most tasks, there are many ways to provide scroll navigation in fluid. Several methods will be discussed, but additional (and possibly better) methods do exist.

### Row Insert
Row insert is one of two scroll action buttons provided by default. The easiest way to implement this action is to leave it as-is.

A custom row insert button/link can be used instead. This may be a good option for those who want more control over the button. If this is the chosen method, the first step is to hide the existing row insert button. This can be accomplished by selecting the 'No Row Insert' checkbox in the scroll area properties use tab (see figure 3).

<p align="center">
[[https://raw.githubusercontent.com/reevesba/peoplecode/master/fluid-scroll-areas/images/fluid-scroll-initial.png|alt=fluidinit]]
**Figure 3: Scroll Area Properties: hiding insert row button.**
</p>

Once the default button is hidden, use one of the two methods described in the following sections.

#### Scroll Action Properties

#### PeopleCode

### Row Delete
Like row insert, row delete is provided by default. Row delete can also be implemented with custom buttons/links, but the 'No Row Delete' checkbox must be checked in the scroll area properties (see figure 4).

<p align="center">
[[https://raw.githubusercontent.com/reevesba/peoplecode/master/fluid-scroll-areas/images/fluid-scroll-initial.png|alt=fluidinit]]
**Figure 4: Scroll Area Properties: hiding delete row button.**
</p>

With the default delete button disabled, custom row delete buttons can be created similarily to the row insert button.

#### Scroll Action Properties

#### PeopleCode

### Previous
First, add a new button/hyperlink to your page.

### Next
First, add a new button/hyperlink to your page.

### Row Counter
A row counter is not really a scroll action, but users are still used to seeing them within scroll areas. A simple row counter can be added with the following steps.

### View All and View 1
These scroll action buttons are slightly more difficult to implement. 

## Styling Fluid Scroll Area Controls
Adding these new controls to the scroll will generally not be enough to please users. You will have to design and organize the page in a practical manner. In addition, form factor display should be heavily considered. Think about how the scroll will display on a mobile device, laptop, and desktop at minimum.

To get started, follow the proceeding steps.

Here are a couple of examples from various projects I have developed at CWU.

<p align="center">
[[https://raw.githubusercontent.com/reevesba/peoplecode/master/fluid-scroll-areas/images/fluid-scroll-initial.png|alt=fluidinit]]
**Figure X: Admissions Application Scroll Area.**
</p>

<p align="center">
[[https://raw.githubusercontent.com/reevesba/peoplecode/master/fluid-scroll-areas/images/fluid-scroll-initial.png|alt=fluidinit]]
**Figure Y: Field Experience Log Scroll Area**
</p>
