# .NET Dockerfile aur CLI Commands ke Mukammal Notes (Roman Urdu)

Yeh notes aap ke .NET Dockerfile ki aik aik line ko aasan zaban (human language) mein samajhne, Docker ke andar ki files dekhne, dot (`.`) aur slash (`/` vs `\`) ke rules, aur baghair Docker ke apne Windows computer par commands test karne ke liye tayyar kiye gaye hain.

---

## 1. Dockerfile ki Aik-Aik Line ka Matlab

Aap ka Dockerfile do hisson (**Stages**) mein bata hua hai:
1. **Build Stage:** App ko compile aur tayyar karna.
2. **Runtime Stage:** Tayyar shuda app ko halkay environment mein chalana.

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:6.0 AS build
WORKDIR /commonsource
COPY *.sln .
COPY apps/FileFormat.Common/*.csproj ./apps/FileFormat.Common/
RUN dotnet restore ./apps/FileFormat.Common/fileformat-common.csproj

COPY apps/FileFormat.Common/. ./apps/FileFormat.Common/
WORKDIR /commonsource/apps/FileFormat.Common
RUN dotnet publish -c release -o /app/ --self-contained false --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:6.0-bookworm-slim
RUN apt-get update && apt-get install -y libgdiplus fontconfig

WORKDIR /app
COPY --from=build /app ./

EXPOSE 80
ENTRYPOINT ["dotnet", "fileformat-common.dll"]
```

### Pehla Hissa: App ko Banana (Build Stage)

1. **`FROM mcr.microsoft.com/dotnet/sdk:6.0 AS build`**
   * **Matlab:** Ek aisa environment (kitchen) tayyar karo jahan .NET 6.0 ka code compile karne ke saare auzaar (SDK - Software Development Kit) maujood hon. Is stage ka naam `build` rakha gaya hai.
2. **`WORKDIR /commonsource`**
   * **Matlab:** Virtual computer ke andar `/commonsource` naam ka folder banao aur ab aglay saare kaam isi folder mein khade ho kar karo.
3. **`COPY *.sln .`**
   * **Matlab:** Apne computer se solution file (`.sln`) uthao aur Docker ke `/commonsource` folder mein copy kar do.
4. **`COPY apps/FileFormat.Common/*.csproj ./apps/FileFormat.Common/`**
   * **Matlab:** Project ki settings wali file (`.csproj`) ko utha kar sahi folder ke andar copy kar do.
5. **`RUN dotnet restore ./apps/FileFormat.Common/fileformat-common.csproj`**
   * **Matlab:** Internet (ya local NuGet cache) se woh saari libraries aur packages download karo jin ki is project ko zaroorat hai.
6. **`COPY apps/FileFormat.Common/. ./apps/FileFormat.Common/`**
   * **Matlab:** Ab baqi ka saara asli code (`.cs` files waghera) apne computer se utha kar Docker ke folder mein copy kar do.
7. **`WORKDIR /commonsource/apps/FileFormat.Common`**
   * **Matlab:** Ab apni jagah badal kar is specific project folder ke bilkul andar aa jao.
8. **`RUN dotnet publish -c release -o /app/ --self-contained false --no-restore`**
   * **Matlab:** Code ko compile karke final app (`.dll`) banao aur `/app/` folder mein save karo:
     * `-c release`: Final aur tez (optimized) version tayyar karo.
     * `-o /app/`: Tayyar shuda files ko `/app/` folder mein rakho.
     * `--self-contained false`: Is mein poora .NET runtime shamil karne ki zaroorat nahi.
     * `--no-restore`: Packages dobara download mat karo kyunki pehle hi restore ho chuke hain.

### Doosra Hissa: App ko Chalana (Runtime Stage)

9. **`FROM mcr.microsoft.com/dotnet/aspnet:6.0-bookworm-slim`**
   * **Matlab:** Ab ek naya, chota aur halka environment lo jis mein sirf app ko **chalane** ki sahulat (ASP.NET Runtime) ho, code likhne ke bhari auzaar (SDK) nahi.
10. **`RUN apt-get update && apt-get install -y libgdiplus fontconfig`**
    * **Matlab:** Linux system ko update karo aur graphics (`libgdiplus`) aur fonts (`fontconfig`) ko handle karne wali zaroori utilities install karo.
11. **`WORKDIR /app`**
    * **Matlab:** Is naye environment mein `/app` folder banao aur us ke andar aa jao.
12. **`COPY --from=build /app ./`**
    * **Matlab:** Pehle hissay (`build`) ke `/app` folder se sirf tayyar shuda app utha kar is naye `/app` folder mein le aao. (Baqi ka faltu code aur cache wahin chhor do).
13. **`EXPOSE 80`**
    * **Matlab:** Container ko batao ke yeh app Port number **80** par web traffic sune gi.
14. **`ENTRYPOINT ["dotnet", "fileformat-common.dll"]`**
    * **Matlab:** Jab container start ho, to `dotnet fileformat-common.dll` command chala kar app ko shuru kar do.

---

## 2. Docker ke Andar ki Files Kaise Dekhein?

* **Terminal ke Zariye:** Chalte hue container ke andar jane ke liye likhein:
  ```bash
  docker exec -it <container_name> /bin/bash
  ```
  *(Agar `/bin/bash` na chale to `/bin/sh` likhein. Andar ja kar `ls` se files dekhein aur `cd` se folder badlein).*
* **Docker Desktop ke Zariye:** Docker Desktop kholein -> **Containers** par jayein -> Apne container par click karein -> Upar **Files** tab par click karke saare folders dekh lein.

---

## 3. Dot (`.`) Lagane ke Rules (Cheat Sheet)

Programming aur Docker mein dot (`.`) ka matlab **"Yahien par" (Current Folder)** hota hai:

| Syntax | Matlab | Misaal |
| :--- | :--- | :--- |
| **Akela `.`** | Current folder (`WORKDIR`) mein seedha rakh do | `COPY *.sln .` |
| **`./folder/`** | Current folder ke andar yeh wala folder | `./apps/FileFormat.Common/` |
| **`folder/.`** | Is folder ko nahi, is ke **andar ki saari files** uthao | `COPY apps/FileFormat.Common/. ...` |
| **`/folder/`** | Bilkul bahar main drive (root) par jao (bina dot ke) | `/app/` |

### File Name vs Wildcard (`*.csproj`)
* **`COPY` command** mein `*.csproj` chalta hai kyunki yeh file-system command hai.
* **`dotnet restore` command** mein poori file ka naam (`fileformat-common.csproj`) dena zaroori hai, warna error aata hai. *(Shortcut: Agar folder mein aik hi `.csproj` file ho to sirf folder ka path de sakte hain: `dotnet restore ./apps/FileFormat.Common/`)*.

---

## 4. NuGet Packages Kahan Save Hote Hain?

* **Docker (Linux) mein:** `/root/.nuget/packages/` mein download hote hain aur project ke `obj/project.assets.json` mein in ka rasta save hota hai. Multi-stage build ki wajah se final image mein yeh kachra shamil nahi hota.
* **Windows mein:** `C:\Users\<AapKaNaam>\.nuget\packages\` mein save hote hain.
* **Zaroori Mashwara:** `.nuget` folder ke purane packages ko **kabhi delete na karein**. Yeh shared cache ke taur par kaam karte hain jis se dobara download karne ka waqt aur internet bachta hai.
* **Check karne ka tareeqa:** Command ke aakhir mein `-v n` lagayein (`dotnet restore ... -v n`) taake screen par tafseel nazar aaye.

---

## 5. Baghair Docker ke Windows par Test Karne ka Tareeqa

Aap apne Windows CMD mein yeh commands chala kar code ko test kar sakte hain:

1. **Project folder mein jayein:**
   ```cmd
   cd D:\WorkDesktop\webapps\web.fileformat.ai
   ```
2. **Packages restore karein:**
   ```cmd
   dotnet restore ./apps/FileFormat.Common/fileformat-common.csproj -v n
   ```
   *(Note: Agar `warning NETSDK1138` aaye ke `net6.0` out of support hai, to ghabrayein nahi—yeh sirf ek ittela hai, code bilkul theek chalega).*
3. **App ko publish karein:**
   ```cmd
   cd apps\FileFormat.Common
   dotnet publish -c release -o C:\test-app --self-contained false --no-restore
   ```
4. **App ko chala kar check karein:**
   ```cmd
   cd C:\test-app
   dotnet fileformat-common.dll
   ```

---

## 6. Windows CMD aur Linux/Docker ke Slash (`\` vs `/`) ka Farq

* **Windows CMD ki commands** (`dir`, `cd`) mein hamesha **Backslash (`\`)** lagayein (jaise: `dir .\apps`). Agar `dir ./apps` likhenge to Windows `/a` ko command option samajh kar error dega (`Parameter format not correct - "pps"`).
* **Linux, Docker, aur `dotnet` CLI commands** mein **Forward Slash (`/`)** bilkul theek kaam karta hai.
