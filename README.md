
URL = "https://shahnazali753-prog.github.io/Anonymous-pass-good/"
KEY = "MANIFOLD"

def vigenere_encrypt(text, key):
    result = ""
    key_index = 0

    for char in text:
        if char.isalpha():
            shift = ord(key[key_index % len(key)].upper()) - 65
            value = ord(char.upper()) - 65

            result += chr((value + shift) % 26 + 65)
            key_index += 1
        else:
            result += char

    return result

print("CLASSIFIED TRANSMISSION")
print("=======================")
print(vigenere_encrypt(URL, KEY))
