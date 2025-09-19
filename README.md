<?php
class Database {
    private $host = "localhost";
    private $user = "root";
    private $pass = "";
    private $dbname = "record_management";
    private $conn;

    public function connect() {
        $this->conn = new mysqli($this->host, $this->user, $this->pass, $this->dbname);
        if ($this->conn->connect_error) {
            die("Connection Failed: " . $this->conn->connect_error);
        }
        return $this->conn;
    }
}
class Employee {
    private $conn;

    public function __construct() {
        $db = new Database();
        $this->conn = $db->connect();
    }

    // CREATE
    public function addEmployee($name, $email, $phone, $department) {
        $sql = "INSERT INTO employees (name, email, phone, department) VALUES (?, ?, ?, ?)";
        $stmt = $this->conn->prepare($sql);
        $stmt->bind_param("ssss", $name, $email, $phone, $department);
        return $stmt->execute();
    }

    // READ ALL
    public function getEmployees() {
        $sql = "SELECT * FROM employees ORDER BY id DESC";
        return $this->conn->query($sql);
    }

    // READ SINGLE
    public function getEmployeeById($id) {
        $sql = "SELECT * FROM employees WHERE id=?";
        $stmt = $this->conn->prepare($sql);
        $stmt->bind_param("i", $id);
        $stmt->execute();
        return $stmt->get_result()->fetch_assoc();
    }

    // UPDATE
    public function updateEmployee($id, $name, $email, $phone, $department) {
        $sql = "UPDATE employees SET name=?, email=?, phone=?, department=? WHERE id=?";
        $stmt = $this->conn->prepare($sql);
        $stmt->bind_param("ssssi", $name, $email, $phone, $department, $id);
        return $stmt->execute();
    }

    // DELETE
    public function deleteEmployee($id) {
        $sql = "DELETE FROM employees WHERE id=?";
        $stmt = $this->conn->prepare($sql);
        $stmt->bind_param("i", $id);
        return $stmt->execute();
    }

    public function __destruct() {
        $this->conn->close();
    }
}
$emp = new Employee();
$action = $_GET['action'] ?? 'list';

// Handle form submissions
if (isset($_POST['add'])) {
    $emp->addEmployee($_POST['name'], $_POST['email'], $_POST['phone'], $_POST['department']);
    header("Location: ?action=list");
}
if (isset($_POST['update'])) {
    $emp->updateEmployee($_POST['id'], $_POST['name'], $_POST['email'], $_POST['phone'], $_POST['department']);
    header("Location: ?action=list");
}
if ($action == 'delete' && isset($_GET['id'])) {
    $emp->deleteEmployee($_GET['id']);
    header("Location: ?action=list");
}
?>
<!DOCTYPE html>
<html>
<head>
    <title>Employee Record Management</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 40px; background: #f4f6f9; }
        h2 { color: #333; }
        table { border-collapse: collapse; width: 100%; background: #fff; margin-top: 20px; }
        table, th, td { border: 1px solid #ccc; }
        th, td { padding: 10px; text-align: left; }
        a, button { background: #007bff; color: #fff; padding: 6px 10px; text-decoration: none; border-radius: 4px; }
        a:hover, button:hover { background: #0056b3; }
        form { background: #fff; padding: 20px; border: 1px solid #ddd; width: 400px; }
        input, select { width: 100%; padding: 8px; margin: 6px 0; }
    </style>
</head>
<body>

<?php if ($action == 'list'): ?>
    <h2>Employee Records</h2>
    <a href="?action=add">+ Add Employee</a>
    <table>
        <tr>
            <th>ID</th><th>Name</th><th>Email</th><th>Phone</th><th>Department</th><th>Actions</th>
        </tr>
        <?php $employees = $emp->getEmployees();
        while($row = $employees->fetch_assoc()): ?>
        <tr>
            <td><?= $row['id'] ?></td>
            <td><?= $row['name'] ?></td>
            <td><?= $row['email'] ?></td>
            <td><?= $row['phone'] ?></td>
            <td><?= $row['department'] ?></td>
            <td>
                <a href="?action=edit&id=<?= $row['id'] ?>">Edit</a>
                <a href="?action=delete&id=<?= $row['id'] ?>" onclick="return confirm('Delete this record?')">Delete</a>
            </td>
        </tr>
        <?php endwhile; ?>
    </table>

<?php elseif ($action == 'add'): ?>
    <h2>Add Employee</h2>
    <form method="post">
        <input type="text" name="name" placeholder="Full Name" required>
        <input type="email" name="email" placeholder="Email Address" required>
        <input type="text" name="phone" placeholder="Phone">
        <input type="text" name="department" placeholder="Department">
        <button type="submit" name="add">Save</button>
    </form>
    <br><a href="?action=list">Back</a>

<?php elseif ($action == 'edit' && isset($_GET['id'])):
    $employee = $emp->getEmployeeById($_GET['id']); ?>
    <h2>Edit Employee</h2>
    <form method="post">
        <input type="hidden" name="id" value="<?= $employee['id'] ?>">
        <input type="text" name="name" value="<?= $employee['name'] ?>" required>
        <input type="email" name="email" value="<?= $employee['email'] ?>" required>
        <input type="text" name="phone" value="<?= $employee['phone'] ?>">
        <input type="text" name="department" value="<?= $employee['department'] ?>">
        <button type="submit" name="update">Update</button>
    </form>
    <br><a href="?action=list">Back</a>

<?php endif; ?>

</body>
</html>

