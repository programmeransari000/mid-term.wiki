# Questio no 2
class Student {
  String name;
  String id;
  List<String> courses = [];

  Student(this.name, this.id);

  void addCourse(String course) {
    courses.add(course);
  }

  void dropCourse(String course) {
    courses.remove(course);
  }

  void displayCourses() {
    print('${name}\'s Courses: ${courses}');
  }
}

void main() {
  // Creating two instances of the Student class
  var student1 = Student('Izhan Ahmed', 'S12345');
  var student2 = Student('Hamza', 'S67890');

  // Adding and displaying courses for the first student
  student1.addCourse('Math');
  student1.addCourse('Urdu');
  student1.displayCourses();

  // Dropping a course and displaying courses for the first student
  student1.dropCourse('Urdu');
  student1.displayCourses();

  // Adding and displaying courses for the second student
  student2.addCourse('English');
  student2.addCourse('Science');
  student2.displayCourses();
}