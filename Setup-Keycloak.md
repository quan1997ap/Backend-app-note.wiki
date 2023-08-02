# Setup vs windows

1. Download JDK : https://www.oracle.com/java/technologies/downloads/#jdk20-windows
2. Download Keycloak : https://www.keycloak.org/getting-started/getting-started-zip
3. Vào thư mục bin :  F:\Work\KeyCloak\keycloak-22.0.1\keycloak-22.0.1\bin
```
  kc.bat start-dev
```

![image](https://github.com/quan1997ap/Backend-app-note/assets/38683698/48e98904-bcbe-4066-b1e2-e0af825239ec)


4. Setup Key cloak
  4.1. Create Realm
  4.2. Create Client
  4.3. Create User
  4.4. Run Client
     - 'app.init.ts' => Sửa config tương ứng. 
     - Version mới 
      ```
          config: {
                url: 'http://localhost:8080',
          .... 
      ```


# Setup vs docker

1. Start docker desktop

2. Pull image

```
  pull keycloak/keycloak:21.0
```

**Start**

![image](https://github.com/quan1997ap/Backend-app-note/assets/38683698/a78e6640-97f4-43b4-8a18-49254c196feb)



# Cấu hình

**Tạo Realm**
![image](https://github.com/quan1997ap/Backend-app-note/assets/38683698/f31efe49-8ec3-4c02-acd6-0fae28922f01)

**Tạo Client**
![image](https://github.com/quan1997ap/Backend-app-note/assets/38683698/4d207260-8c29-4db7-9841-a5a096e089e6)

**Tạo User**
![image](https://github.com/quan1997ap/Backend-app-note/assets/38683698/1eaaaad6-4faa-4369-ba3e-512bbe356144)

**Config Header**
![image](https://github.com/quan1997ap/Backend-app-note/assets/38683698/d6c2605b-403e-4dda-8423-c0a924371826)

