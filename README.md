# Inheritance-Java
// Parent class
class Person {
    String name;
    int age;

    void displayInfo() {
        System.out.println("Name: " + name + ", Age: " + age);
    }
}

// Child class Student inherits Person
class Student extends Person {
    String grade;

    void study() {
        System.out.println(name + " is studying in grade " + grade);
    }
}

// Child class Teacher inherits Person
class Teacher extends Person {
    String subject;

    void teach() {
        System.out.println(name + " is teaching " + subject);
    }
}

public class Main {
    public static void main(String[] args) {
        // Create Student object
        Student s1 = new Student();
        s1.name = "Rahul";
        s1.age = 15;
        s1.grade = "10th";
        s1.displayInfo(); // Inherited from Person
        s1.study();       // Student’s own method

        // Create Teacher object
        Teacher t1 = new Teacher();
        t1.name = "Mrs. Sharma";
        t1.age = 35;
        t1.subject = "Math";
        t1.displayInfo(); // Inherited from Person
        t1.teach();       // Teacher’s own method
    }
}

//output 
Name: Rahul, Age: 15
Rahul is studying in grade 10th
Name: Mrs. Sharma, Age: 35
Mrs. Sharma is teaching Math
