![image of the OML standard](https://github.com/yJjDoAZuae/modular-sUAS/blob/main/doc/wiki/fd1/media/MAUS-FOS_OML.png)

# Objectives

Note that the FOS standard is intended to apply to any potential structural design system.  The FD1 system is only one of many possible structural implementations that comply with the FOS standard.

## Modularity
### Minimally constraining physical interface
The OML is intended to be as geometrically simple as possible while achieving reasonable cross-flow drag efficiency.  The choice this tradeoff is subjective in nature, but is intended to serve a large set of use cases.  The OML interface provides for longitudinal strength members and fasteners, the outer perimeter shape, and the unit length, but defines no other features.

### Allow interchange and re-ordering of fuselage sections. Interchange or re-ordering of fuselage sections does not affect fuselage structure.
The OML uses repeating units of structural sections to allow free interchange and re-ordering of sections.  Structural implementations should provide for commonality of fasteners at the bulkheads to allow for modularity.

### Allow rotation of fuselage sections about the longitudinal axis
A cross section with rotational symmetry allows for rotation of the sections and the integrated systems within them without modification of structure or design dependency relationships with other fuselage sections or external components.

### Provide flat exterior panels for system integration
Integrated systems such as cameras, radios, batteries, etc generally either have rectilinear prismatic shapes themselves, or are easily accommodated by a rectilinear enclosing volume.  Providing a cross section that is nearly square in cross section maximizes flexibility of the interior volume.  Flat panels are simple to design and manufacture, simple to mount components to, can be implemented as a modular unit themselves, and provide design decoupling between the attached components, their mounting system, and other integrated systems within the fuselage.

### Allow longitudinal relocation of external components such as wings
### Provide a geometrically simple exterior shape for wing interface
### Facilitate commonality between implementations

### Derived Objectives
#### Use a constant cross section
#### Use standardized dimension ratios within the cross section
#### Dimensions use a discrete set of multiples in cross section and longitudinal scaling 


# Cross-Section Shape

_dimensioned diagram of the 1U cross section_

Note: dimensional tolerances are considered application dependent and therefore are not included in the standard

## Structural Features

### Longerons

Longerons use U scaling of radius, with the presumption that larger U values will use tube longerons and smaller U values will use solid rod longerons.

### Bulkhead Fasteners

Bulkhead fasteners use approximate U scaling based on the cross sectional area of the fasteners, rounded to common metric fastener diameters.

## Dimensions

### The cross section dimension multiple (U)

### The length dimension multiple (FX)

# Requirement tracing between the Fuselage OML Standard, the FD1 Structural System, and compliant designs

<i> TODO: add diagram of requirement tracing relationships </i>

```mermaid

requirementDiagram

direction RL

functionalRequirement Modularity1.1:::MAUSFOS {
    text: "Minimally constraining physical interface"
}

functionalRequirement Modularity1.2:::MAUSFOS {
    text: "Allow interchange of fuselage sections"
}

functionalRequirement Modularity1.3:::MAUSFOS {
    text: "Allow re-ordering of fuselage sections"
}

functionalRequirement Modularity1.4:::MAUSFOS {
    text: "Interchange or re-ordering of fuselage sections does not affect fuselage structure"
}

functionalRequirement Modularity1.5:::MAUSFOS {
    text: "Allow rotation of fuselage sections about the longitudinal axis"
}

functionalRequirement Modularity1.6:::MAUSFOS {
    text: "Provide flat exterior panels for system integration"
}

functionalRequirement Modularity1.7:::MAUSFOS {
    text: "Allow longitudinal relocation of external components such as wings"
}

functionalRequirement Modularity1.8:::MAUSFOS {
    text: "Provide a geometrically simple exterior shape for wing interface"
}

functionalRequirement Modularity1.9:::MAUSFOS {
    text: "Facilitate commonality between implementations"
}


functionalRequirement Modularity2.1:::MAUSFOS {
    text: "Use a constant cross section"
}

functionalRequirement Modularity2.2:::MAUSFOS {
    text: "Use a rotationally symmetric cross section"
}

functionalRequirement Modularity2.3:::MAUSFOS {
    text: "Use standardized dimension ratios within the cross section"
}

functionalRequirement Modularity2.4:::MAUSFOS {
    text: "Use a discrete set of dimension multiples in cross section and longitudinal scaling"
}

functionalRequirement Modularity:::MAUSFOS {
}

physicalRequirement "MAUS-FOS":::MAUSFOS {
    text: "The MAUS Fuselage Outer Mold Line Standard"
}


functionalRequirement Printability1:::MAUSFD1 {
    text: "Printable using FDM technology"
}

functionalRequirement Printability2:::MAUSFD1 {
    text: "Layer orientation aligned to structural performance needs"
}

functionalRequirement Printability3:::MAUSFD1 {
    text: "Printable without support material"
}

functionalRequirement Printability:::MAUSFD1 {
}

functionalRequirement Assembly1:::MAUSFD1 {
    text: "Components are self-aligning during assembly"
}
functionalRequirement Assembly:::MAUSFD1 {
}

physicalRequirement "MAUS-FD1":::MAUSFD1 {
    text: "The MAUS mostly printable fuselage design system, type 1"
}

element "Fuselage Design":::FuseDes {
    type: "An example design for an aircraft fuselage"
}

Modularity2.1 - refines -> Modularity1.2
Modularity2.1 - refines -> Modularity1.3
Modularity2.1 - refines -> Modularity1.4

Modularity2.1 - refines -> Modularity1.7
Modularity2.1 - refines -> Modularity1.8
Modularity2.1 - refines -> Modularity1.9

Modularity2.2 - refines -> Modularity1.5

Modularity2.3 - refines -> Modularity1.9

Modularity2.4 - refines -> Modularity1.7
Modularity2.4 - refines -> Modularity1.8
Modularity2.4 - refines -> Modularity1.9

Modularity - contains -> Modularity1.1
Modularity - contains -> Modularity1.2
Modularity - contains -> Modularity1.3
Modularity - contains -> Modularity1.4
Modularity - contains -> Modularity1.5
Modularity - contains -> Modularity1.6
Modularity - contains -> Modularity1.7
Modularity - contains -> Modularity1.8
Modularity - contains -> Modularity1.9

Modularity - contains -> Modularity2.1
Modularity - contains -> Modularity2.2
Modularity - contains -> Modularity2.3

"MAUS-FOS" - contains -> Modularity

"MAUS-FD1" - satisfies -> "MAUS-FOS"

Printability - contains -> Printability1
Printability - contains -> Printability2
Printability - contains -> Printability3

"MAUS-FD1" - contains -> Printability

Assembly - contains -> Assembly1

"MAUS-FD1" - contains -> Assembly

"Fuselage Design" - satisfies -> "MAUS-FD1"

classDef MAUSFOS  fill:#400,stroke:#fff,stroke-width:4px
classDef MAUSFD1  fill:#040,stroke:#fff,stroke-width:4px
classDef FuseDes  fill:#004,stroke:#fff,stroke-width:4px

```
