win32 applicationをLoadModuleで起動してみる

```c
//win16
#include <windows.h>
#include <stdio.h>
typedef struct _LOADPARMS {
    WORD      segEnv;         /* child environment  */
    LPSTR     lpszCmdLine;    /* child command tail */
    UINT FAR* lpShow;         /* how to show child  */
    UINT FAR* lpReserved;     /* must be NULL       */
} LOADPARMS;
int WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance, LPSTR lpCmdLine, int nCmdShow)
{
    hInstance;hPrevInstance;lpCmdLine;nCmdShow;
    LOADPARMS params;
    char buffer[200];
    char buf2[1000] = {0};
    UINT show[2];
    HINSTANCE result;
    show[0] = 0;//unknown
    show[1] = 1;
    params.segEnv = NULL;
    params.lpszCmdLine = "";
    params.lpShow = &show;
    params.lpReserved = NULL;
    while (TRUE)
    {
        result = LoadModule("C:\\WINDOWS\\SYSTEM32\\CALC.EXE", &params);
        GetModuleFileName(result, buf2, sizeof(buf2));
        sprintf(buffer, "%d %s\n", result, buf2);
        MessageBox(NULL, buffer, buffer, NULL);
    }
    return 0;
}
```

![image](https://user-images.githubusercontent.com/4075988/43361544-2d04e154-930c-11e8-8e65-40b8310082ba.png)

これからwin32プログラムを実行して帰ってきたHINSTANCEはWINOLDAP.MODのものであるとわかる

WINOLDAP.MODの引数を調べてみたものの組み込みプログラムの引数はhInst=>hTask=>TDB=>PDB=>cmdLine経由では取得できない?

WINOLDAP.MODを差し替えて引数を調べる

```c
//win16
#include <windows.h>
int WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance, LPSTR lpCmdLine, int nCmdShow)
{
    MessageBox(NULL, lpCmdLine, "", NULL);
    return 0;
}
```

![image](https://user-images.githubusercontent.com/4075988/43361562-95530470-930c-11e8-8390-c07a056a3eb4.png)

なんか出てくる
おそらく-WoAWoW32がprefixで20cが中身

20cはPIDではないため内部ハンドル(HGLOBAL16など)かhProcessなどと考えられる

```c
//win32
#include <windows.h>
#include <winternl.h>
#include <psapi.h>
int main(int argc, char *argv[])
{
    if (argc != 3)
    {
        fprintf(stderr, "argc\n");
        return 1;
    }
    ULONG pid;
    if (RtlCharToInteger(argv[1], 10, &pid))
    {
        fprintf(stderr, "RtlCharToInteger\n");
        return 1;
    }
    ULONG unknown_handle;
    if (RtlCharToInteger(argv[2], 10, &unknown_handle))
    {
        fprintf(stderr, "RtlCharToInteger\n");
        return 1;
    }
    HANDLE hProcess = OpenProcess(PROCESS_DUP_HANDLE, FALSE, pid);
    if (!hProcess)
    {
        fprintf(stderr, "OpenProcess\n");
        return 1;
    }
    HANDLE dup = NULL;
    SetLastError(0);
    if (!DuplicateHandle(hProcess, (HANDLE)unknown_handle, GetCurrentProcess(), &dup, 0, FALSE, DUPLICATE_SAME_ACCESS))
    {
        fprintf(stderr, "DuplicateHandle %d\n", GetLastError());
        return 1;
    }
    char buf[1000];
    SetLastError(0);
    if (!K32GetProcessImageFileNameA(dup, buf, sizeof(buf)))
    {
        fprintf(stderr, "K32GetProcessImageFileNameA %d\n", GetLastError());
        CloseHandle(dup);
        CloseHandle(hProcess);
        return 1;
    }
    printf("%.*s\n", 100, buf);
    CloseHandle(dup);
    CloseHandle(hProcess);
    return 0;
}
```

```shell
>ProcessHandleInformation.exe 412 524
\Device\HarddiskVolume1\Windows\System32\calc.exe
```

普通にhProcessだった(終わり)
