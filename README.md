# Docker-ის საფუძვლები — კონტეინერები, იმიჯები და მუდმივი მონაცემები

ეს პროექტი აჩვენებს Docker-ის ძირითად შესაძლებლობებს: კონტეინერების გაშვებას, საკუთარი Python იმიჯის შექმნას და Docker Volume-ის გამოყენებით მონაცემების შენახვას.

## მოთხოვნები

- დაინსტალირებული Docker Desktop (Windows/macOS) ან Docker Engine (Linux)
- გაშვებული Docker სერვისი
- Git და GitHub ანგარიში

> **შენიშვნა სქრინშოთებზე:** ქვემოთ მოცემული ადგილები შეავსეთ თქვენი კომპიუტერიდან გადაღებული რეალური სქრინშოთებით. სქრინშოთები წინასწარ არ არის შექმნილი, რადგან მათში უნდა ჩანდეს თქვენს გარემოში მიღებული შედეგები.

---

# ნაწილი 1 — კონტეინერების გაშვება და შესწავლა

### ნაბიჯი 1. Docker-ის ვერსიის შემოწმება

**Command:**
```bash
docker --version
```

**აღწერა:** ამოწმებს, არის თუ არა Docker დაყენებული და აჩვენებს მის ვერსიას.


![Docker version](screenshots/01-docker-version.png)

### ნაბიჯი 2. Hello World კონტეინერის გაშვება

**Command:**
```bash
docker run hello-world
```

**აღწერა:** Docker ჩამოტვირთავს `hello-world` იმიჯს (თუ ის ჯერ არ არის ჩამოტვირთული), გაუშვებს კონტეინერს და დაბეჭდავს შეტყობინებას, რომ Docker სწორად მუშაობს.



![Hello World](screenshots/02-hello-world.png)

### ნაბიჯი 3. ინტერაქტიული Ubuntu კონტეინერის გაშვება

**Command:**
```bash
docker run -it --name ubuntu-lab ubuntu:24.04 bash
```

**აღწერა:** ჩამოტვირთავს Ubuntu 24.04 იმიჯს საჭიროების შემთხვევაში და გახსნის ინტერაქტიულ ტერმინალს კონტეინერის შიგნით.


![Ubuntu container](screenshots/03-ubuntu-container.png)

### ნაბიჯი 4. curl-ის ინსტალაცია და ინტერნეტის შემოწმება

**Commands (კონტეინერის შიგნით):**
```bash
apt update
apt install -y curl
curl -I https://example.com
```

**აღწერა:** განაახლებს პაკეტების სიას, დააინსტალირებს `curl`-ს და HTTP მოთხოვნით შეამოწმებს ინტერნეტთან წვდომას. წარმატების შემთხვევაში გამოჩნდება HTTP პასუხის სათაურები, მაგალითად `HTTP/2 200` ან გადამისამართების კოდი.



![curl test](screenshots/04-curl-test.png)

### ნაბიჯი 5. კონტეინერიდან გამოსვლა

**Command:**
```bash
exit
```

**აღწერა:** ხურავს Ubuntu-ს ინტერაქტიულ shell-ს. ამ შემთხვევაში კონტეინერიც ჩერდება.

**სქრინშოთი:** ჩასვით სურათი, სადაც ჩანს კონტეინერიდან გამოსვლა.

![Exit container](screenshots/05-exit.png)

### ნაბიჯი 6. კონტეინერების სიის ნახვა

**Command:**
```bash
docker ps -a
```

**აღწერა:** აჩვენებს როგორც გაშვებულ, ისე გაჩერებულ კონტეინერებს. სიაში უნდა გამოჩნდეს `ubuntu-lab` და `hello-world` კონტეინერებიც.



![Container list](screenshots/06-container-list.png)

### ნაბიჯი 7. კონტეინერის გაჩერება და წაშლა (არასავალდებულო)

თუ `ubuntu-lab` ჯერ კიდევ გაშვებულია, გააჩერეთ:

```bash
docker stop ubuntu-lab
```

შემდეგ წაშალეთ:

```bash
docker rm ubuntu-lab
```

**აღწერა:** პირველი ბრძანება აჩერებს კონტეინერს, მეორე კი შლის მას.

**სქრინშოთი:** ჩასვით ბრძანებების შესრულების შედეგი.

![Stop and remove](screenshots/07-stop-remove.png)

---

# ნაწილი 2 — საკუთარი Python აპლიკაციის იმიჯის შექმნა

### ნაბიჯი 1. სამუშაო საქაღალდის შექმნა

**Command (PowerShell):**
```powershell
mkdir docker-python-app
cd docker-python-app
```

**აღწერა:** ქმნის პროექტის საქაღალდეს და გადადის მასში. ამ რეპოზიტორიაში ეს საქაღალდე უკვე წარმოდგენილია პროექტის ძირეულ დირექტორიად.

**სქრინშოთი:** ჩასვით საქაღალდის შექმნის ან პროექტის ფაილების სურათი.

![Project folder](screenshots/08-project-folder.png)

### ნაბიჯი 2. Python სკრიპტის შექმნა

პროექტის `gapp.py` ფაილის შიგთავსი:

```python
from datetime import datetime

print("Hello from my Python Docker application!")
print(f"Container time: {datetime.now().isoformat(timespec='seconds')}")
```

**აღწერა:** პროგრამა ბეჭდავს მისალმებას და კონტეინერის მიმდინარე დროს.

**სქრინშოთი:** ჩასვით `gapp.py` ფაილის გახსნილი კოდის სურათი.

![Python script](screenshots/09-python-script.png)

### ნაბიჯი 3. Dockerfile-ის შექმნა

პროექტის `Dockerfile`:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY app.py .

CMD ["python", "app.py"]
```

**აღწერა:**
- `FROM` — იყენებს Python 3.12-ის მსუბუქ საბაზისო იმიჯს.
- `WORKDIR` — ადგენს სამუშაო დირექტორიას.
- `COPY` — აკოპირებს Python ფაილს იმიჯში.
- `CMD` — კონტეინერის გაშვებისას ასრულებს Python პროგრამას.



![Dockerfile](screenshots/10-dockerfile.png)

### ნაბიჯი 4. Docker იმიჯის აწყობა (Build)

**Command:**
```bash
docker build -t python-docker-app .
```

**აღწერა:** მიმდინარე საქაღალდეში არსებული Dockerfile-ის მიხედვით ქმნის `python-docker-app` სახელის მქონე იმიჯს.

**სქრინშოთი:** ჩასვით ტერმინალის სურათი, სადაც ჩანს წარმატებული build.

![Build image]([screenshots/11-build.png](https://github.com/giorgiekvtimishvili816-droid/docker_homework/blob/762eddd59794101f4dace94f4fca259d3d07cfa6/build%20docker%20app.png))

### ნაბიჯი 5. კონტეინერის გაშვება

**Command:**
```bash
docker run --name python-app-container python-docker-app
```

**აღწერა:** შექმნილი იმიჯიდან უშვებს კონტეინერს და ტერმინალში აჩვენებს Python პროგრამის შედეგს.

**სქრინშოთი:** ჩასვით სურათი, სადაც ჩანს `Hello from my Python Docker application!`.

![Run app](screenshots/12-run-app.png)

### ნაბიჯი 6. იმიჯისთვის დამატებითი თეგის მინიჭება

**Command:**
```bash
docker tag python-docker-app python-docker-app:v1.0
```

**აღწერა:** იმავე იმიჯს ანიჭებს დამატებით თეგს `v1.0`.

**სქრინშოთი:** ჩასვით ბრძანების შესრულების სურათი.

![Tag image](screenshots/13-tag.png)

### ნაბიჯი 7. იმიჯების სიის ნახვა

**Command:**
```bash
docker images
```

**აღწერა:** აჩვენებს კომპიუტერში არსებულ Docker იმიჯებს. სიაში უნდა ჩანდეს `python-docker-app` და მისი `v1.0` თეგი.

**სქრინშოთი:** ჩასვით იმიჯების სიის სურათი.

![Image list](screenshots/14-image-list.png)

---

# ნაწილი 3 — Docker Volume-ების გამოყენება

### ნაბიჯი 1. Named Volume-ის შექმნა

**Command:**
```bash
docker volume create my-shared-volume
```

**აღწერა:** ქმნის მუდმივ Docker Volume-ს სახელით `my-shared-volume`. Volume-ის მონაცემები კონტეინერის წაშლის შემდეგაც ინახება.

**სქრინშოთი:** ჩასვით შექმნის შედეგის სურათი.

![Create volume](screenshots/15-create-volume.png)

### ნაბიჯი 2. პირველი კონტეინერის გაშვება Volume-ით

**Command:**
```bash
docker run -it --name volume-writer -v my-shared-volume:/data ubuntu:24.04 bash
```

**აღწერა:** უშვებს Ubuntu კონტეინერს და აკავშირებს Volume-ს კონტეინერის `/data` დირექტორიასთან.

**სქრინშოთი:** ჩასვით კონტეინერის ტერმინალის სურათი.

![Volume writer](screenshots/16-volume-writer.png)

### ნაბიჯი 3. ფაილის შექმნა Volume-ში

**Commands (კონტეინერის შიგნით):**
```bash
echo "This file is stored in a Docker named volume." > /data/message.txt
cat /data/message.txt
exit
```

**აღწერა:** ქმნის `message.txt` ფაილს `/data` დირექტორიაში, აჩვენებს მის შიგთავსს და გამოდის კონტეინერიდან.

**სქრინშოთი:** ჩასვით სურათი, სადაც ჩანს ფაილის შიგთავსი.

![Create volume file](screenshots/17-create-file.png)

### ნაბიჯი 4. მეორე კონტეინერით მონაცემის შემოწმება

**Command:**
```bash
docker run --rm -v my-shared-volume:/data ubuntu:24.04 cat /data/message.txt
```

**აღწერა:** უშვებს ახალ, დროებით Ubuntu კონტეინერს იმავე Volume-ით. `cat` კითხულობს წინა კონტეინერში შექმნილ ფაილს. თუ ტექსტი გამოჩნდა, მონაცემის შენახვა წარმატებით დადასტურდა.

**სქრინშოთი:** ჩასვით სურათი, სადაც მეორე კონტეინერი აჩვენებს `This file is stored in a Docker named volume.` ტექსტს.

![Verify volume persistence](screenshots/18-volume-verification.png)

---

