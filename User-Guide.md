# Getting started
The application aims to make it easier to build assemblies for OpenTorsion that can be analyzed or exported and used separately with the OpenTorsion Python library.

<div align="center">
 <img alt="Screenshot" src="https://github.com/AaltoIIC/Co-Des-Interface/blob/main/docs/images/screenshots.jpg?raw=true" />
</div>

Key features:
- Defining and editing systems
- Defining and editing components
- Conducting basic analysis on systems or components

**The app can be accessed at: []**

## Basics
OpenTorsion is a Python library made for torsional vibration analysis. In the library, analysis is conducted on assemblies, that are simplified models of powertrains consisting only of disks, shafts, and gears. Normally, assemblies have to be defined in Python using OpenTorsion. This application makes it easier to build and modify these assemblies and conduct some basic analysis on them.

The application works by creating a JSON file describing the system being designed. Each system consists of components connected to each other that are reusable objects, themselves consisting of multiple elements.

# The JSON structure
The application works by creating a JSON description of the powertrain that corresponds to an OpenTorsion assembly.
The general structure of the file is as follows:

```json
    {
        "name": "Example",
        "date": "2024-05-15T18:25:43.134Z",
        "components": [
            {
                "name": "Component1",
                "elements": [
                    {
                        "name": "Element1",
                        "type": "Disk",
                        "damping": 0,
                        "inertia": 8.35e+06
                    }
                ]
            },
            {
                "name": "Component2",
                "elements": [
                    {
                        "name": "Element1",
                        "type": "Disk",
                        "damping": 0,
                        "inertia": 8.35e+06
                    }
                ]
            }
        ],
        "structure": [
            ["Component1.Element1", "Component2.Element1"]
        ]
    }
```

First, the name of the modelled system and the creation time of the file in ISO 8601 format are given:
```json
        "name": "Example",
        "date": "2024-05-15T18:25:43.134Z"
```

Thereafter, each component is defined as a list of elements. Below is an example of a single component description. The component name is compulsory and it shoud be unique to allow referencing to the specific component:
```json
  {
    "name": "Rotor",
    "elements": [
        {
            "name": "Disk",
            "type": "Disk",
            "damping": 1,
            "inertia": 4.03e+03
        },
        {
            "type": "ShaftDiscrete",
            "damping": 0,
            "stiffness": 4.49e+09
        }
    ]
  }
```
## Elements
In the JSON structure, elements are built up like the following:
```
{
    "name": "ElementName",
    "type": "ShaftContinuous",
    "parameterOne": "paramValue",
    [...]
}
```

Elements can currently be four different types: Disk, GearElement, ShaftDiscrete, and ShaftContinuous. The elements have different parameters depending on the type. Some parameters are shared across all element types, and some are specific to a given type.

### Parameters
- `name` (required): The name of the element used to refer to it in the structure field (or in the parent field of a GearElement). Name has to be unique within a component. Type: `string`.
- `type` (required): The type of the element. Can be `Disk`, `GearElement`, `ShaftDiscrete`, or `ShaftContinuous` Type: `string`.
- `excitation` (optional): Excitation can be defined using a list of value pairs. The first element of the pair is the multiple of the harmonic frequency and the second element is the amplitude of the excitations as a percentage. An example of excitation is shown at section "Excitation".


**Specific parameters to Disk:**
- `damping` (required): Viscous damping coefficient of the disk [Nms/rad]. Type: `number`.
- `inertia` (required): Moment of inertia of the disk [kgm^2]. Type: `number`.

**Specific parameters to GearElement:**
- `inertia` (required): Moment of inertia of the GearElement [kgm^2]. Type: `number`.
- `diameter` (required): Diameter of the gear [mm]. Type: `number`.
- `teeth` (optional): The number of cogs the gear has. If given, it overrides diameter value. In a gearbox (gear and its parent gear), use of diameter or teeth should be consistent. Type: `number`.
- `parent` (optional): The name of the parent gear if it has one. One or multiple gears connected to one parent form a gearbox. Type: `string`.

**Specific parameters to ShaftDiscrete:**
- `damping` (required): Viscous damping coefficient of the disk [Nms/rad]. Type: `number`.
- `stiffness` (required): Stiffness of the shaft [Nm/rad]. Type: `number`.

**Specific parameters to ShaftContinuous:**
- `damping` (required): Viscous damping coefficient of the disk [Nms/rad]. Type: `number`.
- `length` (required): Length of the shaft element [mm]. Type: `number`.
- `innerDiameter` (required): Inner diameter of the shaft [mm]. Type: `number`.
- `outerDiameter` (required): Outer diameter of the shaft [mm]. Type: `number`.

### Excitation

Below is an example value of excitation.

```json
"excitation": 
    {
        "type": "excitationValuesRpmPercentage",
        "values" : [
            [4, 0.002302],
            [6, 0.01661],
            [8, 0.003112],
            [10, 0.00281],
            [12, 0.01346],
            [14, 0.002072],
            [16, 0.001147]
        ]
    }
```

## Structure
After the components have been defined, the system structure has to be defined. This is done by presenting the connections between components as a list of value pairs.

Currently, components can only have one input element (which is the only element that is not connected to any other component), but can have multiple output elements.
Output elements are:
- Elements that are followed by a GearElement with a valid parent
- The last element in the component

A structure is only valid if each element is connected to at most one other element, it has no loops, no multiple connected parts, and only output elements of components are connected to the input element of other components.

(More on how connections work at section "System editor constraints".)

The value pair contains two components and the elements of the components that are mechanically connected. An example of system structure is shown below:
```json
    "structure": [
        ["TurbineFront.Disk", "TurbineBack.DiskFront"],
        ["TurbineBack.DiskBack", "Shaft.Shaft"],
        ["Shaft.Shaft", "Gear.GearElement"],
        ["Gear.GearElement", "Shaft2.Shaft"],
        ["Shaft2.Shaft", "Rotor.Disk"],
        ["Gear.GearElement", "Shaft3.Shaft"],
        ["Shaft3.Shaft", "Rotor2.Disk"]
    ]
```

## Example System JSON
This is an example of a Windmill powertrain resembling the system presented in Sopanen, J., Ruuskanen, V., Nerg, J. & Pyrhonen, J. (2011) Dynamic torque analysis of a wind turbine drive train including a direct-driven permanent-magnet generator. IEEE Trans. Ind. Electron. 58 (9), 3859–3867. [https://doi.org/10.1109/TIE.2010.2087301](https://doi.org/10.1109/TIE.2010.2087301)

```json
    {
        "name": "Windmill example",
        "date": "2024-02-08T18:25:43.511Z",
        "components": [
            {
                "name": "Turbine",
                "elements": [
                    {
                        "name": "Disk",
                        "type": "Disk",
                        "damping": 0,
                        "inertia": 8.35e+06
                    }
                ]
            },
            {
                "name": "Shaft",
                "elements": [
                    {
                        "name": "Shaft",
                        "type": "ShaftDiscrete",
                        "damping": 0,
                        "stiffness": 2.10e+08
                    }
                ]
            },
            {
                "name": "Rotor",
                "elements": [
                    {
                        "name": "Disk",
                        "type": "Disk",
                        "damping": 1,
                        "inertia": 4.03e+03
                    },
                    {
                        "type": "ShaftDiscrete",
                        "damping": 0,
                        "stiffness": 4.49e+09
                    },
                    {
                        "type": "Disk",
                        "damping": 0,
                        "inertia": 8.38e+04,
                        "excitation": 
                        {
                            "type": "excitationValuesRpmPercentage",
                            "values" : [
                                [4, 0.002302],
                                [6, 0.01661],
                                [8, 0.003112],
                                [10, 0.00281],
                                [12, 0.01346],
                                [14, 0.002072],
                                [16, 0.001147]
                            ]
                        }
                    }
                ]
            }
        ],
        "structure": [
            ["Turbine.Disk", "Shaft.Shaft"],
            ["Shaft.Shaft", "Rotor.Disk"]
        ]
    }
```

# Usage

## The main page
- On the home page, you'll find all your systems listed. Since you can't create accounts, all your previous work is stored locally in the browser unless you exported your finished systems or components.
- You can duplicate, edit, or remove systems by clicking on the three dots next to the name of the system.
- You can create a new system by clicking on the "Create New System" tile or import JSON files containing systems by clicking on the "Import System" tile.

<div align="center">
 <img alt="Screenshot" width="600px" height="auto" src="https://github.com/AaltoIIC/Co-Des-Interface/blob/main/docs/images/user-guide-1.jpg?raw=true" />
</div>

## The system editor
When you create, import, or edit a system, you'll be taken to the system editor. The system editor makes it possible to add new components to the system, rearrange components, delete them, or rename the system.

<div align="center">
 <img alt="Screenshot" src="https://github.com/AaltoIIC/Co-Des-Interface/blob/main/docs/images/screenshot-1.jpg?raw=true" />
</div>

- On the left sidebar, you can find the components listed. There are some generic components already defined, but you can import or create your own components by clicking on the "New Component" button. You can modify, delete, or duplicate existing components by clicking on the three dots next to their names. Each system has its own components, so you can only see custom components that you created in that given system. To add a component to the system, you can either drag and drop it on the main editor area or click on the "Add" button.
<div align="center">
 <img alt="Screenshot" width="300px" height="auto" src="https://github.com/AaltoIIC/Co-Des-Interface/blob/main/docs/images/user-guide-2.jpg?raw=true" />
</div>

- On the top of the page, there is the top menu with options to go back, import a system (that will replace the system already present in the editor), or analyze the system. In the middle, the name of the system is displayed, which can be edited by clicking on it. On the right, there are options to export the system which will download the system in the JSON format to your machine, or to save the system, which will save it in the browser's memory and take you back to the main page.
<div align="center">
 <img alt="Screenshot" width="200px" height="auto" src="https://github.com/AaltoIIC/Co-Des-Interface/blob/main/docs/images/user-guide-3.jpg?raw=true" />
</div>

- The drag and drop editor is at the center of the screen, where you can move components around and connect them. You can zoom and pan around in the editor and add new components from the sidebar. Each component can be edited by clicking on it (which will also scroll the code editor on the bottom to the part of the code that contains the given component).
  - You can remove the component either by hovering it and clicking the trash icon or by hitting delete/backspace when it is highlighted in the editor.
  - You can create connections between components by dragging the handle of a component and dropping it at the handle of another component. Hovering handles of components will show which element of the component the given handle corresponds to.
<div align="center">
 <img alt="Screenshot" width="200px" height="auto" src="https://github.com/AaltoIIC/Co-Des-Interface/blob/main/docs/images/user-guide-4.jpg?raw=true" />
</div>

- You can also edit the JSON directly in the editor on the bottom, which is always in sync with the drag and drop editor. 
<div align="center">
 <img alt="Screenshot" width="500px" height="auto" src="https://github.com/AaltoIIC/Co-Des-Interface/blob/main/docs/images/user-guide-5.jpg?raw=true" />
</div>

## The component editor
When you create a new component or edit an existing one, you will be taken to the component editor. Its layout is similar to the system editor: there is a sidebar listing the possible elements to add to the component, a drag and drop editor, and a JSON editor.

<div align="center">
 <img alt="Screenshot" src="https://github.com/AaltoIIC/Co-Des-Interface/blob/main/docs/images/screenshot-2.jpg?raw=true" />
</div>


- On the sidebar, you will find a list of elements to use. Each component is made up of elements, of which there are currently four types: `Disk`,`GearElement`, `ShaftDiscrete`, and `ShaftContinuous`.
  - You can add an element to the end of the component by clicking on the 'Add to component' button, or to a certain point of the component by dragging and dropping the element from the sidebar.
<div align="center">
 <img alt="Screenshot" width="450px" height="auto" src="https://github.com/AaltoIIC/Co-Des-Interface/blob/main/docs/images/user-guide-6.jpg?raw=true" />
</div>


- On the top of the page, similarly to the system editor, there is the top menu with options to go back to the system editor, import a component (that will replace the component already present in the editor), or analyze the component. In the middle, the name of the component is displayed, which can be edited by clicking on it. On the right, there is an option to export the component, which will download the component in the JSON format to your machine. (The downloaded JSON will only contain the given component, not a system, so it can only be imported as a component later.) You can also save the component by clicking on the button at the top right, which will save it to the system that is currently being edited.
<div align="center">
 <img alt="Screenshot" width="200px" height="auto" src="https://github.com/AaltoIIC/Co-Des-Interface/blob/main/docs/images/user-guide-7.jpg?raw=true" />
</div>

- The drag and drop editor is at the center of the screen, where you can visually add, remove, edit, and rearrange elements. You see an illustration of the current state of the system, and by hovering over each component, you can see its property values.
  - Rearranging elements: If you drag an element, small signs will appear in between the other components where you can move the element currently being dragged.
<div align="center">
 <img alt="Screenshot" width="250px" height="auto" src="https://github.com/AaltoIIC/Co-Des-Interface/blob/main/docs/images/user-guide-8.jpg?raw=true" />
</div>

  - Editing elements: If you click on an element, the layover will let you edit its properties and define new ones.
  - Removing elements: Once you clicked on the element, you can remove it by clicking on the garbage bin icon at the top right of the layover.
<div align="center">
 <img alt="Screenshot" width="250px" height="auto" src="https://github.com/AaltoIIC/Co-Des-Interface/blob/main/docs/images/user-guide-9.jpg?raw=true" />
</div>

- Similarly to the system editor, you can also edit the JSON directly in the editor on the bottom, which is always in sync with the drag and drop editor. 

## The analysis screen
On the analysis screen, you can get some basic graphs of the given assembly (which can either be a system or a component), such as eigenmodes and a campbell diagram.

<div align="center">
 <img alt="Screenshot" src="https://github.com/AaltoIIC/Co-Des-Interface/blob/main/docs/images/screenshot-3.jpg?raw=true" />
</div>


- On the sidebar, you can see the illustration of the component or system being analyzed and some basic information about it. Below that, there is a menu of the different plots the analysis provides. Clicking on any of them will take you to the given plot.
- On the top, you can see the name of the analysis and go back to edit the system or component that is being analyzed. On the top right, there is an option to download the analysis results as a pdf.
<div align="center">
 <img alt="Screenshot" width="200px" height="auto" src="https://github.com/AaltoIIC/Co-Des-Interface/blob/main/docs/images/user-guide-10.jpg?raw=true" />
</div>

- On the main page, you can see the analysis plots. The plots are interactive, meaning that it's possible to zoom into them and move around in the graph with the icons that appear on the bottom left on hover.
<div align="center">
 <img alt="Screenshot" width="400px" height="auto" src="https://github.com/AaltoIIC/Co-Des-Interface/blob/main/docs/images/user-guide-11.jpg?raw=true" />
</div>


# Warnings and errors

For both systems and components, there are many constraints on the order of elements/components, the possible connections between components, and the possible name of the system. This is to ensure that a system made in the app will correspond to a valid OpenTorsion assembly. There are possibly still ways to make a system or component in the app that OpenTorsion will not accept, but warnings appear about the most common problems.
<div align="center">
 <img alt="Screenshot" src="https://github.com/AaltoIIC/Co-Des-Interface/blob/main/docs/images/user-guide-12.jpg?raw=true" />
 <img alt="Screenshot" src="https://github.com/AaltoIIC/Co-Des-Interface/blob/main/docs/images/user-guide-13.jpg?raw=true" />
</div>

## System editor constraints

In a system, each component has one input element and at least one output element. The input element is always the first element of the component, and output elements are elements that are followed by a gear with a valid parent and the last element of the component. All connections have to be between an output of one component and the input of another. Each input and output element can only have a maximum of one connection.
<div align="center">
 <img alt="Screenshot" width="450px" height="auto" src="https://github.com/AaltoIIC/Co-Des-Interface/blob/main/docs/images/user-guide-14.jpg?raw=true" />
</div>

For the system to be valid, components can't be connected in a loop, i.e., there has to be a component that has no connection coming in to its input.
There has to be at least one component in the system to be valid. If there are multiple components connected together, they have to form one connected part.

Since the system can be treated as one big component, the same constraints apply to the order of elements in systems as to components (see section "Component editor constraints"). This means the following:
  - The system can't start with a component that starts with a shaft-type element and can't end with a component that ends with a shaft-type element.
  - If an output element of a component is a shaft, it can't be connected to an input that is a shaft.
  - If an output element is a gear, it can only be connected to an input that is a shaft.
  - If an output element is a disk, it can't be connected to a gear.

### System editor warnings and errors
  - `System can't consist of multiple connected pieces.`: If there are connections between some components in the system, they have to form one connected part. The multiple connected parts need to be connected or some parts need to be removed.
  - `System can't start with a shaft.`: The first element of the first component of the system is a shaft, which is not allowed.
  - `System can't end with a shaft.`: The last element of one of the last components of the system is a shaft, which is not allowed.
  - `System can't contain two shaft elements connected.`: There is a connection in the system where the output element is a shaft and so is the input element.
  - `System can't contain a disk connected to a gear element.`: There is a connection in the system where the output element is a disk and the input element is a gear.
  - `System can't contain a gear element connected to a non-shaft element.`: Gears can only be connected to shafts, but there is a connection in the system where the output element is a gear and the input element is a disk or another gear.
  - `Date field is missing from JSON.`: The system JSON has to contain a date field, which is the creation time of the system in ISO 8601 format.
  - `Date field in JSON has to be a string in ISO 8601 format.`: There is a date field in the system, but it's malformed.
  - `Components field is missing from JSON.`: The system JSON has to contain a components field, which is an array of components.
  - `Some component(s) in JSON are invalid.`: The components field in the JSON doesn't only contain components (possibly some of the components are malformed).
  - `Structure field is missing from JSON.`: The system JSON has to contain a structure field, which is an array of connections between components.
  - `Structure field in JSON has to be an array of name pairs.`: Some entries in the structure field of the JSON are malformed (i.e., not arrays of two strings).
  - `Structure defined in JSON is invalid.`: The constraints regarding how components can be connected in the system are violated. See section "System editor constraints" to see them.
  - `System JSON is not valid.`: The system JSON is malformed (i.e., it can't be parsed into a JSON file).
  - `System name has to be unique`: There already is a system with the given name, which is not allowed.
  - `Name field is missing from JSON.`: The system JSON has to contain a name field.
  - `Name field in JSON has to be a string.`: The system JSON contains name field, but it's not of type `string`.
  - `Name field in JSON is invalid.`: The system name contains illegal characters such as newline or special symbols.
  - `Components are connected in a loop`: There has to be a component in the system that has no component connected to its input (the first component of the system).
  - `Component names in JSON are not unique.`: There already is a system with the given name, which is not allowed.

## Component editor constraints

In components not containing gears, components form a sequence of shafts and disks that appear in the order they are in the "elements" list of the component JSON. In geared assemblies, gears can start a new branch of the assembly, and all the elements that come after the gear in the "elements" list will be connected to that gear until another gear starts a new branch.

<div align="center">
 <img alt="Screenshot" width="400px" height="auto" src="https://github.com/AaltoIIC/Co-Des-Interface/blob/main/docs/images/user-guide-15.jpg?raw=true" />
 <p align="center">In the given component, elements appear in the following order:<br/>
Disk 1, Shaft 1, Gear 1, Shaft 2, Disk 2, Gear 2 (with Gear 1 as parent), Shaft 3, Disk 3</p>
</div>

Below the elements, their node number is visible. OpenTorsion works with nodes, and it can't work with nodes that have no weight. For this reason, there are some constraints regarding the possible order of elements:
  - **A component can't start or end with a shaft.**
  - **Two shafts can't be connected directly.**

If there are multiple disks next to each other in a component, they are treated as one big disk with the weight of the two disks. Because of this, multiple disks can come directly next to each other, but gears can't.
  - **Gears can only come after shafts (unless they are the first element).**
  - **Gears have to be followed by shafts (unless they are output elements).**

### Component editor warnings and errors
  - `Component can't start with a shaft.`: The first element of the component is a shaft, which is not allowed (unless the component only consists of a shaft).
  - `Two shafts can't be connected.`: There are two shafts following each other (even ShaftDiscrete and ShaftContinuous can't be connected).
  - `Disk element can't be connected to a gear element.`: There is a disk directly following a gear, which is not allowed.
  - `Gear element can only be connected to a shaft.`: There is a gear (without a valid parent) directly following a disk or another gear, which is not allowed.
  - `Output elements can't be shafts.`: The last element of the component or an element that is followed by a gear with a valid parent is a shaft, which is not allowed. 
  - `Name field is missing.`: The component JSON has to contain a name field.
  - `Name field has to be a string.`: The component JSON contains name field but it's not of type `string`.
  - `Name field is invalid.`: The component name contains illegal characters such as newline or special symbols.
  - `Component name has to be unique.`: There already is a component in the current system with the given name, which is not allowed.
  - `Elements field is missing from JSON.`: The component JSON has to contain an elements field, which is an array of elements.
  - `Elements field in JSON has to be an array.`: The elements field in the component JSON is not an array.
  - `Some elements are invalid. Please check the element properties.`: The elements field in the JSON doesn't only contain elements (possibly some of the elements are malformed).
  - `Component must have at least one element.`: The component doesn't contain any elements.
  - `Component JSON is not valid.`: The component JSON is malformed (i.e., it can't be parsed into a JSON file).