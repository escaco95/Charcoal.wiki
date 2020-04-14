2020.04.14
***
```C#
//=====================================================================================================================================
using System;
using System.Runtime.InteropServices;
//=====================================================================================================================================
/// <summary>
/// Windows 10 버전에서 작동하는 데스크탑 계층에 위치한 윈도우 창입니다.
/// 바탕화면 뒤에 깔리는 윈도우를 구현하고 싶을 때, 해당 창의 핸들값을 이용합니다.
/// </summary>
public static class ProgramManager
{
    //---------------------------------------------------------------------------------------------------------------------------------
    /// <summary>
    /// 윈도우를 찾습니다.
    /// <para>조건에 맞는 창의 핸들값(<see cref="IntPtr"/>)을 반환하며, 주어진 조건에 맞는 윈도우를 찾지 못했을 경우 <see cref="IntPtr.Zero"/> 를 반환합니다.</para>
    /// </summary>
    /// <param name="lpClassName">찾을 윈도우의 클래스 이름을 입력합니다. 클래스 이름이 생략(=null)된 경우 윈도우 이름으로 찾습니다.</param>
    /// <param name="lpWindowName">찾을 윈도우의 윈도우 창 제목을 입력합니다. 윈도우 이름이 생략(=null)된 경우 클래스 이름을 이용하여 찾습니다.</param>
    /// <returns></returns>
    [DllImport("user32")]
    static extern IntPtr FindWindow(string lpClassName, string lpWindowName);
    /// <summary>
    /// 임의의 윈도우 핸들을 지정한 윈도우 핸들의 자식 창으로 설정합니다.
    /// </summary>
    /// <param name="hWndChild">임의의 윈도우 핸들입니다.</param>
    /// <param name="hWndNewParent">새로운 부모 창을 지정합니다.</param>
    /// <returns></returns>
    [DllImport("user32.dll", SetLastError = true)]
    static extern IntPtr SetParent(IntPtr hWndChild, IntPtr hWndNewParent);
    //---------------------------------------------------------------------------------------------------------------------------------
    /// <summary>
    /// <see cref="ProgramManager"/>가 갖는 윈도우 창의 lpClassName입니다.
    /// </summary>
    public static readonly string ClassName = "Progman";
    /// <summary>
    /// <see cref="ProgramManager"/>가 갖는 윈도우 창의 lpWindowName입니다.
    /// </summary>
    public static readonly string WindowName = "Program Manager";
    /// <summary>
    /// <see cref="ProgramManager"/>창의 핸들입니다.
    /// 이 값이 <see cref="IntPtr.Zero"/>라면, 사용자의 PC가 현재 <see cref="ProgramManager"/>를 사용할 수 없는 상황이라는 것을 의미합니다.
    /// <para><seealso cref="Exists"/>: 사용 가능 여부를 반환하는 static 멤버입니다.</para>
    /// </summary>
    public static IntPtr Handle { get { return FindWindow(ClassName, WindowName); } }
    /// <summary>
    /// 사용자의 PC에 <see cref="ProgramManager"/>가 존재하는지의 여부를 확인합니다.
    /// 이 값이 <see cref="false"/>라면, <see cref="ProgramManager"/>를 사용할 수 없는 상황이라는 것을 의미합니다.
    /// </summary>
    public static bool Exists { get { return (Handle != IntPtr.Zero); } }
    /// <summary>
    /// 임의의 윈도우 핸들을 <see cref="ProgramManager"/>의 자식 창으로 설정합니다. 동작에 실패하면 <see cref="IntPtr.Zero"/>를 반환합니다.
    /// </summary>
    /// <param name="hWndNewChild">자식 창으로 설정할 임의의 윈도우 핸들입니다.</param>
    public static IntPtr SetChild(IntPtr hWndNewChild) { return SetParent(hWndNewChild, Handle); }
    //---------------------------------------------------------------------------------------------------------------------------------
}
//=====================================================================================================================================
```
2019.05.21
***
```C#
using System;
using System.Runtime.InteropServices;
/// <summary>
/// 'user32.dll' API Wrapper 클래스입니다.
/// 윈도우 핸들에 관한 다양한 기능을 제공합니다.
/// </summary>
public static partial class User32
{
    /// <summary>
    /// 윈도우를 찾습니다.
    /// <para>조건에 맞는 창의 핸들값(<see cref="IntPtr"/>)을 반환하며, 주어진 조건에 맞는 윈도우를 찾지 못했을 경우 <see cref="IntPtr.Zero"/> 를 반환합니다.</para>
    /// </summary>
    /// <param name="lpClassName">찾을 윈도우의 클래스 이름을 입력합니다. 클래스 이름이 생략(=null)된 경우 윈도우 이름으로 찾습니다.</param>
    /// <param name="lpWindowName">찾을 윈도우의 윈도우 창 제목을 입력합니다. 윈도우 이름이 생략(=null)된 경우 클래스 이름을 이용하여 찾습니다.</param>
    /// <returns></returns>
    [DllImport("user32")]
    public static extern IntPtr FindWindow(string lpClassName, string lpWindowName);
    /// <summary>
    /// 임의의 윈도우 핸들을 지정한 윈도우 핸들의 자식 창으로 설정합니다.
    /// </summary>
    /// <param name="hWndChild">임의의 윈도우 핸들입니다.</param>
    /// <param name="hWndNewParent">새로운 부모 창을 지정합니다.</param>
    /// <returns></returns>
    [DllImport("user32.dll", SetLastError = true)]
    public static extern IntPtr SetParent(IntPtr hWndChild, IntPtr hWndNewParent);
}
```
```C#
using System;

public static partial class User32
{
    /// <summary>
    /// Windows 10 버전에서 작동하는 데스크탑 계층에 위치한 윈도우 창입니다.
    /// 바탕화면 뒤에 깔리는 윈도우를 구현하고 싶을 때, 해당 창의 핸들값을 이용합니다.
    /// </summary>
    public static class ProgramManager
    {
        /// <summary>
        /// <see cref="ProgramManager"/>가 갖는 윈도우 창의 lpClassName입니다.
        /// </summary>
        public static readonly string ClassName = "Progman";
        /// <summary>
        /// <see cref="ProgramManager"/>가 갖는 윈도우 창의 lpWindowName입니다.
        /// </summary>
        public static readonly string WindowName = "Program Manager";
        /// <summary>
        /// <see cref="ProgramManager"/>창의 핸들입니다.
        /// 이 값이 <see cref="IntPtr.Zero"/>라면, 사용자의 PC가 현재 <see cref="ProgramManager"/>를 사용할 수 없는 상황이라는 것을 의미합니다.
        /// <para><seealso cref="Exists"/>: 사용 가능 여부를 반환하는 static 멤버입니다.</para>
        /// </summary>
        public static IntPtr Handle { get { return FindWindow(ClassName, WindowName); } }
        /// <summary>
        /// 사용자의 PC에 <see cref="ProgramManager"/>가 존재하는지의 여부를 확인합니다.
        /// 이 값이 <see cref="false"/>라면, <see cref="ProgramManager"/>를 사용할 수 없는 상황이라는 것을 의미합니다.
        /// </summary>
        public static bool Exists { get { return (Handle != IntPtr.Zero); } }
        /// <summary>
        /// 임의의 윈도우 핸들을 <see cref="ProgramManager"/>의 자식 창으로 설정합니다. 동작에 실패하면 <see cref="IntPtr.Zero"/>를 반환합니다.
        /// </summary>
        /// <param name="hWndNewChild">자식 창으로 설정할 임의의 윈도우 핸들입니다.</param>
        public static IntPtr SetChild(IntPtr hWndNewChild) { return SetParent(hWndNewChild, Handle); }
    }
}
```