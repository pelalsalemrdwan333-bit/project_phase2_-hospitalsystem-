# Smart Hospital Assistant 🏥

## 1. Project Overview

Smart Hospital Assistant is an ontology-based project developed using **Protégé** and **OWL (Web Ontology Language)**.

The main idea is to use logical relationships and automated reasoning to classify doctors based on the departments they work in, without manually specifying their medical specialties.

## 2. The Core Idea

The project represents a hospital containing departments and doctors.

Instead of manually assigning a specialty to every doctor, we simply specify the department where the doctor works. The system automatically infers the doctor's specialty using ontology relationships and logical rules.

**Example:**

- Dr. Ahmed works in the Cardiology department.
- The Cardiology department has the specialty Cardiology.
- The reasoner automatically infers that Dr. Ahmed is a Cardiologist.

This means we do not need to manually assign `hasSpecialty = Cardiology` to Dr. Ahmed.

## 3. Project Files

The project contains the following files:

| File | Description |
|---|---|
| `SmartHospital.owl` | The main ontology file containing classes, properties, individuals, and logical rules. |
| `queries.sparql` | A collection of SPARQL queries for retrieving information from the ontology. |
| `test_reasoner.py` | An optional Python script for testing the reasoning functionality outside Protégé. |

## 4. Technologies Used

- **Protégé:** For creating and managing the ontology.
- **OWL:** For representing knowledge and relationships.
- **HermiT Reasoner:** For performing automatic logical inference.
- **SPARQL:** For querying the ontology.
- **Python:** For optional automated testing.

## 5. Ontology Structure

### Classes

The project includes the following main classes:

- `Person`
  - `Doctor`
  - `Nurse`
  - `Patient`
- `Department`
- `Specialty`
- `Hospital`

### Object Properties

The main relationships include:

- `worksIn`: Connects a doctor to the department where they work.
- `hasSpecialty`: Connects a department or doctor to a medical specialty.
- `treatedBy`: Connects a patient to the doctor treating them.

### Data Properties

The ontology also contains properties for storing information such as:

- `name`
- `age`
- `phone`
- `yearsOfExperience`
- `floorNumber`

## 6. How Does the Inference Work?

The project uses logical rules and a property chain to infer information automatically.

The process works as follows:

1. Each department is associated with a medical specialty.
2. Each doctor is assigned to a department using `worksIn`.
3. A property chain allows the system to infer the doctor's specialty from their department.
4. The HermiT reasoner processes these relationships and automatically classifies the doctor.

**Example:**

| Department | Specialty | Inferred Doctor Classification |
|---|---|---|
| Cardiology | Cardiology | Cardiologist |
| Neurology | Neurology | Neurologist |

### Additional Classifications

The ontology also supports two additional classifications:

- **SeniorDoctor:** A doctor with 15 or more years of experience.
- **DepartmentHead:** A doctor who is responsible for heading a department.

These classifications are inferred automatically based on the defined ontology rules.

## 7. How to Run the Project in Protégé

1. Download and install [Protégé](https://protege.stanford.edu/).
2. Open the `SmartHospital.owl` file.
3. Navigate to **Reasoner → HermiT**.
4. Click **Start Reasoner**.
5. Open the **Individuals** tab.
6. Select any doctor to view their inferred classifications and relationships.

**Note:** Inferred information appears highlighted in yellow in Protégé, indicating that it was derived by the reasoner rather than explicitly asserted.

## 8. Try It Yourself

You can test the automatic inference functionality by adding a new doctor:

1. Create a new individual under the `Doctor` class.
2. Assign the relationship `worksIn` to `Dept_Neurology`.
3. Do not manually assign any specialty to the doctor.
4. Run the HermiT reasoner again.
5. Check the doctor's inferred classification.

The system should automatically classify the doctor as a **Neurologist** based on the department's specialty.

## 9. Project Goal

The goal of this project is to demonstrate how ontology engineering, semantic relationships, and automated reasoning can be used to build an intelligent hospital knowledge system.

It shows how information can be inferred automatically instead of being entered manually, making the system more organized, reusable, and intelligent.

---

**Project:** Smart Hospital Assistant  
**Domain:** Healthcare / Medical Ontology  
**Developed Using:** Protégé, OWL, HermiT, SPARQL, and Python
