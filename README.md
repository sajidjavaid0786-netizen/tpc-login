import requests
import sys

# Yeh aapke Admin Dashboard ki database file ka link hona chahiye
# Filhal hum isay manually check karne wala banate hain

def login():
    print("==============================")
    print("      TPC CLIENT LOGIN        ")
    print("==============================")
    
    user_key = input("\n[!] Enter License Key: ")
    
    # Yahan hum check karenge (Logic)
    # Professional apps mein ye online database se check hota hai
    
    if user_key.startswith("TPC-"):
        print("\n[✔] Login Successful!")
        print("[!] Access Granted until: 2026-05-30")
        # Yahan aapka asli tool (Mod/Hack/Script) start hoga
    else:
        print("\n[✘] Invalid Key! Contact @Sajid786 for Buying.")
        sys.exit()

if __name__ == "__main__":
    login()
    
