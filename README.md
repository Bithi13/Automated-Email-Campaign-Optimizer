# Automated-Email-Campaign-Optimizer
import smtplib
from email.mime.text import MIMEText
from email.mime.multipart import MIMEMultipart

def send_email(subject, body, to_email):
    from_email = "your_email@example.com"
    password = "your_password"

    msg = MIMEMultipart()
    msg['From'] = from_email
    msg['To'] = to_email
    msg['Subject'] = subject

    msg.attach(MIMEText(body, 'plain'))

    server = smtplib.SMTP('smtp.gmail.com', 587)
    server.starttls()
    server.login(from_email, password)

    text = msg.as_string()
    server.sendmail(from_email, to_email, text)
    server.quit()

# Example of sending an email
send_email("Subject Line Example", "Hello, this is a test message.", "recipient@example.com")
