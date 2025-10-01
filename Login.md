Welcome to the github.com-13-SAS- wiki!
import javax.swing.*; // For GUI components
import java.awt.*; // For layout and fonts
import java.awt.event.*; // For button clicks

public class SimpleLoginPage {
    public static void main(String[] args) {
        // Create the main window
        JFrame frame = new JFrame("Login Page");
        frame.setSize(300, 250); // Small window size
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE); // Close when exit
        frame.setLayout(new FlowLayout()); // Simple layout: components in a row

        // Title label
        Label title = new Label("Log in");
        title.setFont(new Font("Arial", Font.BOLD, 20)); // Bigger font for title
        frame.add(title);

        // User type dropdown
        Label userLabel = new Label("User Type:");
        String[] types = {"Select", "Administrative", "Teacher","Student","Parent"}; 
        ComboBox<String> userType = new ComboBox<>(types);
        frame.add(userLabel);
        frame.add(userType);

        // Email field
        JLabel emailLabel = new JLabel("Email:");
        JTextField emailField = new JTextField(15); // 15 characters wide
        frame.add(emailLabel);
        frame.add(emailField);

        // Password field
        JLabel passwordLabel = new JLabel("Password:");
        JPasswordField passwordField = new JPasswordField(15); // Hidden text
        frame.add(passwordLabel);
        frame.add(passwordField);

        // Login button
        JButton loginButton = new JButton("Login");
        loginButton.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                // Get input values
                String type = (String) userType.getSelectedItem();
                String email = emailField.getText();
                String password = new String(passwordField.getPassword());

                // Basic check for empty fields
                if (type.equals("Select") || email.isEmpty() || password.isEmpty()) {
                    JOptionPane.showMessageDialog(frame, "Please fill all fields!");
                } else {
                    JOptionPane.showMessageDialog(frame, "Logging in as " + type + ": " + email);
                }
            }
        });
        frame.add(loginButton);

        // Forgot Password label (clickable)
        JLabel forgotLabel = new JLabel("Forgot Password?");
        forgotLabel.setForeground(Color.BLUE); // Blue text like a link
        forgotLabel.addMouseListener(new MouseAdapter() {
            public void mouseClicked(MouseEvent e) {
                JOptionPane.showMessageDialog(frame, "Password recovery clicked!");
            }
        });
        frame.add(forgotLabel);

        // Register button
        JButton registerButton = new JButton("Register Me");
        registerButton.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                JOptionPane.showMessageDialog(frame, "Go to registration!");
            }
        });
        frame.add(registerButton);

        // Show the window
        frame.setVisible(true);
    }
}
