import javax.swing.*;
import java.awt.*;
import java.awt.event.*;

public class LoginPage extends JFrame {
    private JTextField idField;
    private JPasswordField passwordField;
    private JButton loginButton, signUpButton;

    public LoginPage() {
        setTitle("Student Assistant Login");
        setSize(800, 500);
        setDefaultCloseOperation(EXIT_ON_CLOSE);
        setLocationRelativeTo(null);
        setLayout(null);

        // Background image
        JLabel bg = new JLabel(new ImageIcon("assets/bg_main.png"));
        bg.setBounds(0, 0, 800, 500);
        add(bg);

        // CNSAT logo (optional)
        JLabel logo = new JLabel(new ImageIcon("assets/logo_cnsat.png"));
        logo.setBounds(30, 20, 100, 100);
        bg.add(logo);

        // Login Panel
        JPanel loginPanel = new JPanel();
        loginPanel.setLayout(null);
        loginPanel.setBackground(new Color(255, 255, 255, 230)); // semi-transparent white
        loginPanel.setBounds(250, 100, 300, 300);
        bg.add(loginPanel);

        // Title
        JLabel title = new JLabel("Log In", SwingConstants.CENTER);
        title.setFont(new Font("SansSerif", Font.BOLD, 22));
        title.setBounds(0, 20, 300, 30);
        loginPanel.add(title);

        // Student ID
        JLabel idLabel = new JLabel("Student Assistant ID:");
        idLabel.setBounds(40, 70, 200, 20);
        loginPanel.add(idLabel);

        idField = new JTextField();
        idField.setBounds(40, 90, 220, 30);
        loginPanel.add(idField);

        // Password
        JLabel passLabel = new JLabel("Password:");
        passLabel.setBounds(40, 130, 200, 20);
        loginPanel.add(passLabel);

        passwordField = new JPasswordField();
        passwordField.setBounds(40, 150, 220, 30);
        loginPanel.add(passwordField);

        // Login Button
        loginButton = new JButton("Log In");
        loginButton.setBounds(40, 200, 220, 35);
        loginButton.setBackground(new Color(140, 0, 0));
        loginButton.setForeground(Color.WHITE);
        loginButton.setFocusPainted(false);
        loginPanel.add(loginButton);

        // Sign Up link
        JLabel signUpLabel = new JLabel("Don't have an account?");
        signUpLabel.setBounds(40, 250, 150, 20);
        loginPanel.add(signUpLabel);

        signUpButton = new JButton("Sign up");
        signUpButton.setBounds(190, 250, 70, 20);
        signUpButton.setBackground(Color.WHITE);
        signUpButton.setForeground(new Color(140, 0, 0));
        signUpButton.setBorderPainted(false);
        signUpButton.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
        loginPanel.add(signUpButton);

        // Example action
        loginButton.addActionListener(e -> {
            String id = idField.getText();
            String pass = new String(passwordField.getPassword());

            if (id.equals("admin") && pass.equals("1234")) {
                JOptionPane.showMessageDialog(this, "Login successful!");
                // next window logic here
            } else {
                JOptionPane.showMessageDialog(this, "Invalid credentials.");
            }
        });

        setVisible(true);
    }

    public static void main(String[] args) {
        new LoginPage();
    }
}
