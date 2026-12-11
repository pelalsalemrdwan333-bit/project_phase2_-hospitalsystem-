The Core Idea

We have a hospital with departments and doctors. Instead of typing each doctor's specialty by hand, we only state which department the doctor works in, and the system figures out the specialty on its own.

Example: if we say "Dr. Ahmed works in the Cardiology department," and the system knows the Cardiology department's specialty is Cardiology, it infers that Dr. Ahmed is a Cardiologist without being told.

The Files
SmartHospital.owl: the project itself, which you open in Protégé.
queries.sparql: ready-made questions you can ask the project, like "Who are the cardiologists?"
test_reasoner.py: an optional Python test you can run outside Protégé, and you can ignore it if you like.
Running It in Protégé
Download Protégé and open SmartHospital.owl.
Start the reasoner from Reasoner > HermiT > Start reasoner. The reasoner is the "brain" that does the inferring.
Open any doctor in the Individuals tab. Their specialty and classification appear highlighted in yellow. Yellow means we didn't write it ourselves, the system inferred it.
What's Inside the Project
Classes (types): Person (Doctor, Nurse, Patient), Department, Specialty, Hospital.
Object properties (relationships): for example worksIn, hasSpecialty, and treatedBy.
Data properties (values): name, age, phone, years of experience, floor number.
How the Inference Works
Every department has a specialty (Cardiology department → Cardiology).
For each doctor, we only state their department.
A rule inside the project says: "A doctor takes the specialty of the department they work in." This is called a property chain.
The doctor is then classified automatically: Cardiology makes them a Cardiologist, Neurology makes them a Neurologist, and so on.
Two extra classifications exist: SeniorDoctor for 15 or more years of experience, and DepartmentHead for doctors who head a department.
Try It Yourself

Add a new doctor and set only worksIn = Dept_Neurology. Run the reasoner, and the doctor is classified as a Neurologist without you ever writing their specialty.

Adding a New Specialty
Add a new specialty (for example, Urology).
Add a new department and link it to that specialty.
Add two classes, one for the department and one for the doctor, following the same pattern as the existing ones.

