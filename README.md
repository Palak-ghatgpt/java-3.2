model/
view/
controller/
util/
package util;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class DatabaseUtil {
    private static final String URL = "jdbc:mysql://localhost:3306/student_db?useSSL=false&serverTimezone=UTC";
    private static final String USER = "your_db_user";
    private static final String PASSWORD = "your_db_password";

    static {
        try {
            Class.forName("com.mysql.cj.jdbc.Driver");  // load driver
        } catch (ClassNotFoundException e) {
            e.printStackTrace();
        }
    }

    public static Connection getConnection() throws SQLException {
        return DriverManager.getConnection(URL, USER, PASSWORD);
    }
}
package model;

public class Student {
    private int id;
    private String name;
    private String email;
    private int age;

    public Student() { }

    public Student(int id, String name, String email, int age) {
        this.id = id;
        this.name = name;
        this.email = email;
        this.age = age;
    }

    public Student(String name, String email, int age) {
        this.name = name;
        this.email = email;
        this.age = age;
    }

    // getters & setters
    public int getId() { return id; }
    public void setId(int id) { this.id = id; }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }

    public int getAge() { return age; }
    public void setAge(int age) { this.age = age; }

    @Override
    public String toString() {
        return "Student [id=" + id + ", name=" + name + ", email=" + email + ", age=" + age + "]";
    }
}
package model;

import util.DatabaseUtil;

import java.sql.*;
import java.util.ArrayList;
import java.util.List;

public class StudentDAO {

    public void saveStudent(Student student) throws SQLException {
        String sql = "INSERT INTO students(name, email, age) VALUES (?, ?, ?)";
        try (Connection conn = DatabaseUtil.getConnection();
             PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setString(1, student.getName());
            ps.setString(2, student.getEmail());
            ps.setInt(3, student.getAge());
            ps.executeUpdate();
        }
    }

    public void updateStudent(Student student) throws SQLException {
        String sql = "UPDATE students SET name=?, email=?, age=? WHERE id=?";
        try (Connection conn = DatabaseUtil.getConnection();
             PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setString(1, student.getName());
            ps.setString(2, student.getEmail());
            ps.setInt(3, student.getAge());
            ps.setInt(4, student.getId());
            ps.executeUpdate();
        }
    }

    public void deleteStudent(int id) throws SQLException {
        String sql = "DELETE FROM students WHERE id=?";
        try (Connection conn = DatabaseUtil.getConnection();
             PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setInt(1, id);
            ps.executeUpdate();
        }
    }

    public Student getStudentById(int id) throws SQLException {
        String sql = "SELECT * FROM students WHERE id=?";
        try (Connection conn = DatabaseUtil.getConnection();
             PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setInt(1, id);
            try (ResultSet rs = ps.executeQuery()) {
                if (rs.next()) {
                    Student s = new Student();
                    s.setId(rs.getInt("id"));
                    s.setName(rs.getString("name"));
                    s.setEmail(rs.getString("email"));
                    s.setAge(rs.getInt("age"));
                    return s;
                }
            }
        }
        return null;
    }

    public List<Student> getAllStudents() throws SQLException {
        List<Student> list = new ArrayList<>();
        String sql = "SELECT * FROM students";
        try (Connection conn = DatabaseUtil.getConnection();
             Statement stmt = conn.createStatement();
             ResultSet rs = stmt.executeQuery(sql)) {
            while (rs.next()) {
                Student s = new Student();
                s.setId(rs.getInt("id"));
                s.setName(rs.getString("name"));
                s.setEmail(rs.getString("email"));
                s.setAge(rs.getInt("age"));
                list.add(s);
            }
        }
        return list;
    }
}
package view;

import model.Student;

import java.util.List;
import java.util.Scanner;

public class StudentView {
    private Scanner scanner = new Scanner(System.in);

    public int showMenuAndGetChoice() {
        System.out.println("\n=== Student Management ===");
        System.out.println("1. Add Student");
        System.out.println("2. Update Student");
        System.out.println("3. Delete Student");
        System.out.println("4. View All Students");
        System.out.println("5. View Student By ID");
        System.out.println("0. Exit");
        System.out.print("Enter choice: ");
        return scanner.nextInt();
    }

    public Student getStudentDetails() {
        System.out.print("Enter name: ");
        String name = scanner.next();
        System.out.print("Enter email: ");
        String email = scanner.next();
        System.out.print("Enter age: ");
        int age = scanner.nextInt();
        return new Student(name, email, age);
    }

    public int getStudentId() {
        System.out.print("Enter student ID: ");
        return scanner.nextInt();
    }

    public void showStudent(Student s) {
        if (s != null) {
            System.out.println(s);
        } else {
            System.out.println("Student not found.");
        }
    }

    public void showStudentList(List<Student> list) {
        if (list.isEmpty()) {
            System.out.println("No students found.");
        } else {
            for (Student s : list) {
                System.out.println(s);
            }
        }
    }

    public void showMessage(String message) {
        System.out.println(message);
    }
}
package controller;

import model.Student;
import model.StudentDAO;
import view.StudentView;

import java.sql.SQLException;
import java.util.List;

public class StudentController {
    private StudentView view;
    private StudentDAO dao;

    public StudentController(StudentView view, StudentDAO dao) {
        this.view = view;
        this.dao = dao;
    }

    public void start() {
        while (true) {
            int choice = view.showMenuAndGetChoice();
            try {
                switch (choice) {
                    case 1:
                        Student newStudent = view.getStudentDetails();
                        dao.saveStudent(newStudent);
                        view.showMessage("Student added.");
                        break;
                    case 2:
                        int updateId = view.getStudentId();
                        Student studentToUpdate = dao.getStudentById(updateId);
                        if (studentToUpdate != null) {
                            Student updatedData = view.getStudentDetails();
                            updatedData.setId(updateId);
                            dao.updateStudent(updatedData);
                            view.showMessage("Student updated.");
                        } else {
                            view.showMessage("Student not found.");
                        }
                        break;
                    case 3:
                        int deleteId = view.getStudentId();
                        dao.deleteStudent(deleteId);
                        view.showMessage("Student deleted (if existed).");
                        break;
                    case 4:
                        List<Student> all = dao.getAllStudents();
                        view.showStudentList(all);
                        break;
                    case 5:
                        int id = view.getStudentId();
                        Student s = dao.getStudentById(id);
                        view.showStudent(s);
                        break;
                    case 0:
                        view.showMessage("Exiting...");
                        return;
                    default:
                        view.showMessage("Invalid choice. Try again.");
                }
            } catch (SQLException e) {
                view.showMessage("Database error: " + e.getMessage());
                e.printStackTrace();
            }
        }
    }
}
import controller.StudentController;
import model.StudentDAO;
import view.StudentView;

public class App {
    public static void main(String[] args) {
        StudentView view = new StudentView();
        StudentDAO dao = new StudentDAO();
        StudentController controller = new StudentController(view, dao);
        controller.start();
    }
}

        

