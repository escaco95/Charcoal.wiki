*** 2020.04.14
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
    [DllImport("user32.dll", SetLastError = true)]
    static extern IntPtr FindWindowEx(IntPtr hwndParent, IntPtr hwndChildAfter, string lpszClass, string lpszWindow);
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
    public static readonly string ShellDllDefaultViewClassName = "SHELLDLL_DefView";
    public static readonly string FolderViewClassName = "SysListView32";
    public static readonly string FolderViewWindowName = "FolderView";
    public static IntPtr ProgMan { get => FindWindow(ClassName, WindowName); }
    public static IntPtr ShellDllDefaultView
    {
        get
        {
            var progman = ProgMan;
            return (progman != IntPtr.Zero)
                ? FindWindowEx(progman, IntPtr.Zero, ShellDllDefaultViewClassName, null)
                : IntPtr.Zero;
        }
    }
    public static IntPtr FolderView
    {
        get
        {
            var shelldlldefview = ShellDllDefaultView;
            return (shelldlldefview != IntPtr.Zero)
                ? FindWindowEx(shelldlldefview, IntPtr.Zero, FolderViewClassName, FolderViewWindowName)
                : IntPtr.Zero;
        }
    }
    /// <summary>
    /// <see cref="ProgramManager"/>창의 핸들입니다.
    /// 이 값이 <see cref="IntPtr.Zero"/>라면, 사용자의 PC가 현재 <see cref="ProgramManager"/>를 사용할 수 없는 상황이라는 것을 의미합니다.
    /// <para><seealso cref="Exists"/>: 사용 가능 여부를 반환하는 static 멤버입니다.</para>
    /// </summary>
    public static IntPtr Handle { get => FolderView; }
    /// <summary>
    /// 사용자의 PC에 <see cref="ProgramManager"/>가 존재하는지의 여부를 확인합니다.
    /// 이 값이 <see cref="false"/>라면, <see cref="ProgramManager"/>를 사용할 수 없는 상황이라는 것을 의미합니다.
    /// </summary>
    public static bool Exists { get { return (Handle != IntPtr.Zero); } }
    /// <summary>
    /// 임의의 윈도우 핸들을 <see cref="ProgramManager"/>의 자식 창으로 설정합니다. 동작에 실패하면 <see cref="IntPtr.Zero"/>를 반환합니다.
    /// </summary>
    /// <param name="hWndNewChild">자식 창으로 설정할 임의의 윈도우 핸들입니다.</param>
    public static bool SetChild(IntPtr hWndNewChild) {
        //SetWindowPos(hWndNewChild, HWND_BOTTOM, 0, 0, 500, 700, );
        SetParent(hWndNewChild, ShellDllDefaultView);
        return SetWindowPos(hWndNewChild, FolderView, 0, 0, 4480, 1440, SetWindowPosFlags.SWP_NOMOVE | SetWindowPosFlags.SWP_NOSIZE);
        //return SetParent(FolderView, ShellDllDefaultView);
    }
    //---------------------------------------------------------------------------------------------------------------------------------  

    [DllImport("user32.dll", SetLastError = true)]
    static extern bool SetWindowPos(IntPtr hWnd, IntPtr hWndInsertAfter, int X, int Y, int cx, int cy, SetWindowPosFlags uFlags);
    
    [Flags]
    public enum SetWindowPosFlags : uint
    {
        // ReSharper disable InconsistentNaming

        /// <summary>
        ///     If the calling thread and the thread that owns the window are attached to different input queues, the system posts the request to the thread that owns the window. This prevents the calling thread from blocking its execution while other threads process the request.
        /// </summary>
        SWP_ASYNCWINDOWPOS = 0x4000,

        /// <summary>
        ///     Prevents generation of the WM_SYNCPAINT message.
        /// </summary>
        SWP_DEFERERASE = 0x2000,

        /// <summary>
        ///     Draws a frame (defined in the window's class description) around the window.
        /// </summary>
        SWP_DRAWFRAME = 0x0020,

        /// <summary>
        ///     Applies new frame styles set using the SetWindowLong function. Sends a WM_NCCALCSIZE message to the window, even if the window's size is not being changed. If this flag is not specified, WM_NCCALCSIZE is sent only when the window's size is being changed.
        /// </summary>
        SWP_FRAMECHANGED = 0x0020,

        /// <summary>
        ///     Hides the window.
        /// </summary>
        SWP_HIDEWINDOW = 0x0080,

        /// <summary>
        ///     Does not activate the window. If this flag is not set, the window is activated and moved to the top of either the topmost or non-topmost group (depending on the setting of the hWndInsertAfter parameter).
        /// </summary>
        SWP_NOACTIVATE = 0x0010,

        /// <summary>
        ///     Discards the entire contents of the client area. If this flag is not specified, the valid contents of the client area are saved and copied back into the client area after the window is sized or repositioned.
        /// </summary>
        SWP_NOCOPYBITS = 0x0100,

        /// <summary>
        ///     Retains the current position (ignores X and Y parameters).
        /// </summary>
        SWP_NOMOVE = 0x0002,

        /// <summary>
        ///     Does not change the owner window's position in the Z order.
        /// </summary>
        SWP_NOOWNERZORDER = 0x0200,

        /// <summary>
        ///     Does not redraw changes. If this flag is set, no repainting of any kind occurs. This applies to the client area, the nonclient area (including the title bar and scroll bars), and any part of the parent window uncovered as a result of the window being moved. When this flag is set, the application must explicitly invalidate or redraw any parts of the window and parent window that need redrawing.
        /// </summary>
        SWP_NOREDRAW = 0x0008,

        /// <summary>
        ///     Same as the SWP_NOOWNERZORDER flag.
        /// </summary>
        SWP_NOREPOSITION = 0x0200,

        /// <summary>
        ///     Prevents the window from receiving the WM_WINDOWPOSCHANGING message.
        /// </summary>
        SWP_NOSENDCHANGING = 0x0400,

        /// <summary>
        ///     Retains the current size (ignores the cx and cy parameters).
        /// </summary>
        SWP_NOSIZE = 0x0001,

        /// <summary>
        ///     Retains the current Z order (ignores the hWndInsertAfter parameter).
        /// </summary>
        SWP_NOZORDER = 0x0004,

        /// <summary>
        ///     Displays the window.
        /// </summary>
        SWP_SHOWWINDOW = 0x0040,

        // ReSharper restore InconsistentNaming
    }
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