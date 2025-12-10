# Data Model: AI & Humanoid Robotics Textbook Generator

## Entities

### Textbook
**Description**: The main container for all textbook content
- **Fields**:
  - id: string (unique identifier)
  - title: string (textbook title)
  - subject: string (e.g., "AI & Humanoid Robotics")
  - target_audience: string (e.g., "undergraduate/graduate students")
  - difficulty_level: enum (beginner, intermediate, advanced, mixed)
  - programming_language: string (default: "Python")
  - chapters: list of Chapter objects
  - metadata: object (author, date_created, version, etc.)
  - export_formats: list of strings (pdf, docx, epub)
  - simulation_environment: string (e.g., "PyBullet", "Gazebo")

**Validation Rules**:
- title must be 1-200 characters
- target_audience must be one of predefined values
- chapters list must have 1-100 elements
- export_formats must be supported formats

### Chapter
**Description**: A single chapter within the textbook
- **Fields**:
  - id: string (unique identifier)
  - title: string (chapter title)
  - number: integer (chapter number in sequence)
  - difficulty_level: enum (beginner, intermediate, advanced)
  - topic: string (main topic covered)
  - objectives: list of strings (learning objectives)
  - content: string (main content in markdown format)
  - sections: list of Section objects
  - exercises: list of Exercise objects
  - code_examples: list of CodeExample objects
  - lab_activities: list of LabActivity objects
  - summary: string (chapter summary)
  - prerequisites: list of strings (required knowledge)

**Validation Rules**:
- title must be 1-100 characters
- number must be positive
- sections list must have 1-20 elements
- exercises list must have 0-10 elements

### Section
**Description**: A subsection within a chapter
- **Fields**:
  - id: string (unique identifier)
  - title: string (section title)
  - number: string (e.g., "1.2" for section 2 of chapter 1)
  - content: string (section content in markdown format)
  - diagrams: list of Diagram objects
  - subsections: list of Section objects (for nested sections)

**Validation Rules**:
- title must be 1-100 characters
- number must follow proper hierarchical format
- subsections must not exceed 3 levels of nesting

### Exercise
**Description**: Practice problems and quizzes within chapters
- **Fields**:
  - id: string (unique identifier)
  - title: string (exercise title)
  - type: enum (multiple_choice, coding, essay, lab, problem_set)
  - difficulty_level: enum (beginner, intermediate, advanced)
  - question: string (the exercise question)
  - options: list of strings (for multiple choice)
  - correct_answer: string or list (correct answer(s))
  - explanation: string (explanation of the solution)
  - code_template: string (starter code for coding exercises)
  - hints: list of strings (helpful hints)

**Validation Rules**:
- type must be one of predefined values
- options required for multiple_choice type
- correct_answer must match the question type

### CodeExample
**Description**: Code snippets and examples within the textbook
- **Fields**:
  - id: string (unique identifier)
  - title: string (example title)
  - language: string (e.g., "Python", "Pseudocode")
  - code: string (the actual code)
  - description: string (what the code demonstrates)
  - explanation: string (step-by-step explanation)
  - simulation_integration: boolean (whether it integrates with sim environment)
  - dependencies: list of strings (required libraries/packages)

**Validation Rules**:
- language must be supported language
- code must be syntactically valid for the language
- dependencies must be valid package names

### LabActivity
**Description**: Practical lab exercises using simulation environments
- **Fields**:
  - id: string (unique identifier)
  - title: string (lab title)
  - difficulty_level: enum (beginner, intermediate, advanced)
  - objective: string (what the lab teaches)
  - environment: string (simulation environment name)
  - steps: list of strings (step-by-step instructions)
  - starter_code: string (code to start with)
  - expected_outcome: string (what students should achieve)
  - assessment_criteria: list of strings (how the lab is evaluated)
  - time_estimate: integer (estimated time in minutes)

**Validation Rules**:
- difficulty_level must be one of enum values
- steps list must not be empty
- time_estimate must be positive

### Diagram
**Description**: Visual elements to support learning
- **Fields**:
  - id: string (unique identifier)
  - title: string (diagram title)
  - type: enum (flowchart, system_architecture, 3d_model, graph, schematic)
  - description: string (what the diagram illustrates)
  - file_path: string (path to image file)
  - caption: string (caption for the diagram)
  - alt_text: string (accessibility text)

**Validation Rules**:
- type must be one of predefined values
- file_path must exist and be accessible
- caption must be provided

## Relationships

- Textbook **1-to-many** Chapter (a textbook contains multiple chapters)
- Chapter **1-to-many** Section (a chapter contains multiple sections)
- Chapter **1-to-many** Exercise (a chapter contains multiple exercises)
- Chapter **1-to-many** CodeExample (a chapter contains multiple code examples)
- Chapter **1-to-many** LabActivity (a chapter contains multiple lab activities)
- Section **1-to-many** Section (a section can contain subsections, up to 3 levels)
- Chapter **1-to-many** Diagram (a chapter can reference multiple diagrams)

## State Transitions

- Textbook: draft → in_review → published
- Chapter: not_started → writing → review → approved → integrated
- Exercise: proposed → draft → reviewed → approved → active

## Validation Rules Summary

- All text fields have appropriate length constraints
- Enum fields are validated against predefined values
- Required relationships are enforced (e.g., chapters must belong to a textbook)
- Difficulty levels are consistent across related content
- Dependencies between chapters are tracked and validated