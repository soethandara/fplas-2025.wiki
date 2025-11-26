> (1) **Get** 3 docker images on the **command prompt(cmd)**.
```
docker pull soethandara/fplas-backend-2025:v1
docker pull soethandara/fplas-nginx-2025:v1
docker pull soethandara/fplas-frontend-2025:v1
```

> (2) **Change** the Desktop directory on the **command prompt(cmd)**.

```
cd Desktop
```

> (3) **Download** the project from 
[here](https://github.com/user-attachments/files/20439906/fplas-2025.zip). 
<!-- 
> (3) If have no **Git** in your PC, **Download** the project from 
[here](https://github.com/user-attachments/files/18135781/fplas-2024.zip) , **Move** the project to Desktop and **Unzip** them.

   Or

> If have **Git** in your PC, **Clone** the project from Github on the **command prompt(cmd)**. Then, the project directory named **fplas-2025** on the PC's Desktop. 
```
git clone https://github.com/soethandara/fplas-2025.git
```
-->

> (4) **Move** the project to Desktop and **Unzip** them. 

> (5) **Open** the **docker-compose.yml** file in the "fplas-2025" project.

> (6) **Modify** the following directory to match your PC's Desktop directory. 

```
C:\\Users\\User\\Desktop\\results:/app/addon/output 

to

C:\\Users\\Soe\\Desktop\\results:/app/addon/output (when PC username is Soe)
```
or 
```
/C:/Users/Soe/Desktop/results:/app/addon/output (when PC username is Soe)
```

> [!CAUTION]
> / or \ \ is depends on your PC setup. Thus, try one of them until you see the **results** directory on PC's Desktop.

<img width="1007" alt="Image" src="https://github.com/user-attachments/assets/c0c08e8d-ae88-47d7-bdd5-c88c42039c26" />

> Then, the **results** directory appears on PC's Desktop.

> (7) **Go** to the fplas-2025 Project directory from the **command prompt(cmd)** and **Run** docker compose up.

```
cd fplas-2025/fplas-2025 (or) cd fplas-2025
```

```
docker compose up
```

> (8) **Open** Chrome browser and navigate to **http://localhost:4000/**

 <img src="https://github.com/lynnhtetaung/fplas-2024/blob/blog/assets/page1.png" alt="flutter" width="800" />

<!-- <a href="#flutter-programmaing-assistant-system-with-docker" style="font-size: 0.1px; color: #FF0000;">if back to top ↑ </a>
<hr style="border-top: 2px solid #333;"> -->

<a href="https://github.com/soethandara/fplas-2025?tab=readme-ov-file#4-about-exercises" style="font-size: 0.1px; color: #FF0000;"> Go to Step 4 </a>
<hr style="border-top: 2px solid #333;">

