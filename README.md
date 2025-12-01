# 📦 Como extrair arquivos divididos (.7z.001, .7z.002…) no macOS

Siga estes passos simples para juntar e extrair arquivos divididos e obter o arquivo final (como um `.iso`).

---

## ✅ 1. Instalar o 7-Zip no Mac

1. Abra o **Terminal**.
2. Instale o 7-Zip:

```sh
brew install p7zip
```

---

## ✅ 2. Colocar todos os arquivos na mesma pasta

Certifique-se de que todos os arquivos estão juntos, por exemplo:

```
arquivo.7z.001
arquivo.7z.002
arquivo.7z.003
```

---

## ✅ 3. Extrair o conteúdo

1. No Terminal, vá até a pasta onde estão os arquivos.
   Exemplo, se estão em **Downloads**:

```sh
cd ~/Downloads
```

2. Extraia usando o comando:

```sh
7z x arquivo.7z.001
```

O programa vai juntar automaticamente todas as partes.

---

## 🎉 4. Pronto!

Você verá o arquivo final (por exemplo, um **arquivo.iso**) sendo criado na mesma pasta.

---

## ❗ Problemas comuns

* Se aparecer erro, verifique se **todas as partes** estão presentes e nomeadas corretamente.
* Para testar os arquivos, use:

```sh
7z t arquivo.7z.001
```
