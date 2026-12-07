# Space Invaders

**Space Invaders** é um clone do clássico jogo de arcade, desenvolvido como parte do processo seletivo do **Fellowship of the Game (FoG-USP)**. O projeto foi desenvolvido a partir de um dos templates de jogos disponibilizados durante o processo seletivo.

O jogo apresenta diferentes tipos de inimigos e variações na jogabilidade original, mas não possui as barreiras de proteção presentes no jogo clássico.

## Jogabilidade

- Jogabilidade inspirada no Space Invaders clássico.
- Diferentes tipos de inimigos, com características distintas.
- Variações nas mecânicas do jogo original.
- Ausência das barreiras de proteção.

## Plataformas

- **Desktop** – Versão para computadores.
- **Android** – Versão para dispositivos Android.

## Download

As versões compiladas estão disponíveis na pasta [`builds`](builds/):

- [Space_Invaders.jar](builds/Space_Invaders.jar) – Versão desktop.
- [Space_Invaders.apk](builds/Space_Invaders.apk) – Versão Android.

## Tecnologias

- Java
- [LibGDX](https://libgdx.com/)
- Gradle

## Estrutura do Projeto

```text
Space_Invaders/
├── android/          # Inicialização e configurações do Android
├── assets/           # Recursos do jogo (imagens, sons etc.)
├── core/             # Lógica principal e código compartilhado
├── desktop/          # Inicialização e configurações da versão desktop
├── builds/           # Versões compiladas (.jar e .apk)
├── gradle/
├── build.gradle
└── settings.gradle
```

## Compilação

O projeto utiliza o Gradle Wrapper, portanto não é necessário instalar o Gradle separadamente.

### Desktop

Para compilar a versão desktop:

```powershell
.\gradlew.bat desktop:dist
```

### Android

Para gerar o APK de depuração:

```powershell
.\gradlew.bat android:assembleDebug
```

O APK será gerado em:

```text
android/build/outputs/apk/debug/android-debug.apk
```

Para instalá-lo em um dispositivo Android conectado via USB, com a depuração USB habilitada:

```powershell
.\gradlew.bat android:installDebug
```

## Requisitos

- JDK 11
- Android SDK (necessário apenas para compilar a versão Android)

---

*Desenvolvido como parte do processo seletivo do Fellowship of the Game (FoG-USP).* 