# Домашнє завдання №2. Файлова система і права доступу

## Завдання 1. Ієрархія каталогів Linux

```bash
cd /
ls

cd /etc
ls

cd /home
ls
```

---

## Завдання 2. Файли, каталоги та посилання

```bash
cd ~

mkdir lab2

cd lab2

touch file.txt

cp file.txt copy.txt

mv copy.txt renamed.txt

ln file.txt hardlink.txt

ln -s file.txt symlink.txt

find ~ -name "file.txt"
```

Приклад результату:

```bash
/home/student/lab2/file.txt
```

---

## Завдання 3. Права доступу

```bash
ls -l file.txt

chmod 444 file.txt

chmod u+w file.txt

umask

umask 022
```

---

## Завдання 4. Користувачі

```bash
sudo useradd -m trainee

sudo usermod -aG sudo trainee

cat /etc/passwd | grep trainee
```

Приклад результату:

```bash
trainee:x:1001:1001::/home/trainee:/bin/bash
```
