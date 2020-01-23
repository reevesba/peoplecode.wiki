# Introduction
Developing scroll areas in fluid can be surprising. In classic, several row action buttons are provided by default. These include row insert, row delete, top, previous, row counter, next, bottom, find and view all. In contrast, fluid scroll areas only include row insert and row delete by default. According to a paper published by Oracle, scroll buttons are not yet supported in fluid scroll areas [1]. Many users rely on this functionality and would find the page to be less useful without it.

This wiki will discuss the development of some of these row action buttons/links and is meant to serve as a quick-start guide or reference. 

# Definitions
- Previous: Controls how a user can move to a previous row in the grid. Image is the default setting, and the Show Previous Row button is the default image. 
- Row Counter: Tracks the number of rows in the grid and in which row the cursor focuses. Text is the default setting, and, for example, 1-6 of 6 appears in the navigation bar if the grid has six rows.  
- View All: Enables the user to view all rows of data at once. Text is the default setting using View All as the Message Catalog entry. 
- Insert/Delete: Select to display Insert and Delete buttons on each grid row at runtime. The action buttons can appear on the left or right side of the scroll area. Click the properties button to open the Body Area Row Action Button Properties dialog box. 

# Classic Scroll Area Example
The following page is a setup page for CWU's field experience log. The purpose is to associate school with school districts. Scroll level 0 shows the school district and the scroll area at level 1 shows the related schools. As you can see, this page is implemeted in the classic paradigm. 

[[https://raw.githubusercontent.com/reevesba/peoplecode/master/fluid-scroll-areas/images/classic-scroll.png|alt=classicscroll]]

The hightlighted row action buttons are provided by default. As I will show, the same is not true when converting to the fluid user interface design. 

# Fluid Scroll Area Example
The first step is to save a copy of the classic page as a fluid page. 

[[https://raw.githubusercontent.com/reevesba/peoplecode/master/fluid-scroll-areas/images/save-as-classic-1.png|alt=saveas1]]

Name the page and select ok.

[[https://raw.githubusercontent.com/reevesba/peoplecode/master/fluid-scroll-areas/images/save-as-classic-2.png|alt=saveas2]]

Next, edit the page properties to make it fluid. 

[[https://raw.githubusercontent.com/reevesba/peoplecode/master/fluid-scroll-areas/images/page-props.png|alt=pageprops]]

Note: It will be necessary to create a new fluid component for the fluid page. As the focus of this wiki is scroll area development, this step will not be covered.

[[https://raw.githubusercontent.com/reevesba/peoplecode/master/fluid-scroll-areas/images/fluid-scroll-initial.png|alt=fluidinit]]

As you can see, the scroll area doesn't appear how you would expect it to. The row actions buttons will need to be implemented by a developer.

## Implementing Fluid Scroll Area Controls

### Row Insert

### Row Delete

### Previous

### Next

### Row Counter

### View All

## Styling Fluid Scroll Area Controls
