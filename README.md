# surendhar
import string, secrets  chars = string.ascii_letters + string.digits + string.punctuation pwd = "".join(secrets.choice(chars) for _ in range(16)) print(f"Generated Password: {pwd}")
