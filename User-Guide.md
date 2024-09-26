# Getting started:
The application aims to make it easier to build assemblies for OpenTorsion that can be analyzed or exported and used separately with the OpenTorsion Python library.

Key features:
- Defining and editing systems
- Defining and editing components
- Conducting basic analysis on systems or components

**The app can be accessed at: []**

## Basics
OpenTorsion is a Python library made for torsional vibration analysis. In the library, analysis is conducted on assemblies, which are simplified models of powertrains consisting only of disks, shafts, and gears. Normally, assemblies have to be defined in Python using OpenTorsion. This application makes it easier to build and modify these assemblies and conduct some basic analysis on them.

## The JSON structure:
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
```

Elements can be currently four different types: Disk, GearElement, ShaftDiscrete, and ShaftContinuous. The elements have different parameters depending on the type. Some parameters are shared across all element types, and some are specific to a given type.

**Generic parameters**:
- `name` (required): The name of the element used to refer to it in the structure field. Name has to be unique within a component. Type: `string`.
- `type` (required): The type of the element. Can be `Disk`, `GearElement`, `ShaftDiscrete`, or `ShaftContinuous` Type: `string`.
- `excitation` (optional): Excitation can be defined using a list of valuepairs. The first element of the pair is the multiple of the harmonic frequency and the second element is the amplitude of the excitations as a percentage. An example of excitation is shown at section excitation.


**Specific parameters to Disk:**
- `name`:
- `damping`:

### Excitation:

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