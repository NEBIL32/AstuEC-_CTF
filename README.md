# AstuEC_CTF
AstuEC Cybersecurity 
# XOR Decryption Tool
# Accepts a single-byte XOR key and HEX ciphertext.

def xor_decrypt(ciphertext, key):
    # Convert hexadecimal ciphertext into bytes
    encrypted_bytes = bytes.fromhex(ciphertext)

    # XOR each encrypted byte with the key
    decrypted_bytes = bytes(byte ^ key for byte in encrypted_bytes)

    # Convert decrypted bytes into readable text
    return decrypted_bytes.decode("utf-8", errors="replace")


try:
    # Get the XOR key from the user
    key_input = input("Enter XOR key: ").strip()

    # Accept decimal keys (42) or hexadecimal keys (0x2a)
    if key_input.lower().startswith("0x"):
        key = int(key_input, 16)
    else:
        key = int(key_input, 10)

    # Check that the key fits in one byte
    if not 0 <= key <= 255:
        raise ValueError("Key must be between 0 and 255.")

    # Get encrypted ciphertext
    ciphertext = input("Enter ciphertext (HEX): ").strip()

    # Decrypt and display the result
    plaintext = xor_decrypt(ciphertext, key)

    print("\nDecrypted message:", plaintext)

except ValueError as error:
    print("Input error:", error)

"""READ me 
to run this python source code on the kali linux terminal you need to create file
by using command: nano filename.py then we copy this source code to the file then
we save the file after we have saved the file we run this code using command:python3 filename.py
after we run the command it starts executing this source code."""
    
