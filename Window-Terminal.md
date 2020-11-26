## Install
> https://github.com/microsoft/terminal

Install the [Windows Terminal from the Microsoft Store](https://www.microsoft.com/ko-kr/p/windows-terminal/9n0dx20hk701).

### Color Scheme
> https://windowsterminalthemes.dev/

Solarized Dark - Patched 선택 후 Get theme 클릭.

```json
"profiles": {
  "defaults": {
      "colorScheme": "Solarized Dark - Patched"
    },
    "list": []
  },
  "schemes": [
    {
      "name": "Solarized Dark - Patched",
      "black": "#002831",
      "red": "#d11c24",
      "green": "#738a05",
      "yellow": "#a57706",
      "blue": "#2176c7",
      "purple": "#c61c6f",
      "cyan": "#259286",
      "white": "#eae3cb",
      "brightBlack": "#475b62",
      "brightRed": "#bd3613",
      "brightGreen": "#475b62",
      "brightYellow": "#536870",
      "brightBlue": "#708284",
      "brightPurple": "#5956ba",
      "brightCyan": "#819090",
      "brightWhite": "#fcf4dc",
      "background": "#001e27",
      "foreground": "#708284"
    }
  ],
}
```

## WSL2
[Windows 10에 Linux용 Windows 하위 시스템 설치 가이드](https://docs.microsoft.com/ko-kr/windows/wsl/install-win10) 참고

```ps
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```

[x64 머신용 최신 WSL2 Linux 커널 업데이트 패키지](https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi) 설치
```ps
wsl --set-default-version 2
```

- [Ubuntu 20.04 LTS](https://www.microsoft.com/store/apps/9n6svws3rx71) 설치