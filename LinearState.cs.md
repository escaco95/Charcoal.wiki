```C#
using System;
public enum LinearStateEventType { Start, Resume, Suspend, End }
/// <summary>
/// 상태의 선형적 전이를 이벤트 단위로 다루는 개체입니다.
/// </summary>
/// <typeparam name="T">해당 <see cref="LinearState{T}"/>가 취할 수 있는 Enum 상태입니다.</typeparam>
public class LinearState<T> where T : Enum
{
    T _current = default;
    /// <summary>
    /// 현재 상태를 Get 또는 Change 합니다.
    /// </summary>
    public T Current { get { if (!Initialized) throw new InvalidOperationException($"초기화되지 않은 {this}를 Get 했습니다."); return _current; } set { Change(value); } }
    public bool Initialized { get; private set; } = false;
    public bool Suspended { get; private set; } = true;
    /// <summary>
    /// 현재 상태를 <see cref="StateSuspend"/> 합니다.
    /// <para><see cref="InvalidOperationException"/> : <see cref="Initialized"/> 값이 <see cref="false"/> 이거나 <see cref="Suspended"/> 값이 <see cref="true"/> 입니다.</para>
    /// </summary>
    /// <exception cref="InvalidOperationException"></exception>
    public void Suspend()
    {
        if (!Initialized)
            throw new InvalidOperationException($"초기화되지 않은 {this}를 Suspend 했습니다.");
        if (Suspended)
            throw new InvalidOperationException($"{this}가 이미 Suspend 상태입니다.");
        Suspended = true;
        StateSuspend?.Invoke(this, new LinearStateEventArgs(_current, LinearStateEventType.Suspend));
        StateChanged?.Invoke(this, new LinearStateEventArgs(_current, LinearStateEventType.Suspend));
    }
    /// <summary>
    /// 현재 상태를 <see cref="StateResume"/> 합니다.
    /// <para><see cref="InvalidOperationException"/> : <see cref="Initialized"/> 값이 <see cref="false"/> 이거나 <see cref="Suspended"/> 값이 <see cref="false"/> 입니다.</para>
    /// </summary>
    /// <exception cref="InvalidOperationException"></exception>
    public void Resume()
    {
        if (!Initialized)
            throw new InvalidOperationException($"초기화되지 않은 {this}를 Resume 했습니다.");
        if (!Suspended)
            throw new InvalidOperationException($"{this}는 Suspend 상태가 아닙니다.");
        Suspended = false;
        StateResume?.Invoke(this, new LinearStateEventArgs(_current, LinearStateEventType.Resume));
        StateChanged?.Invoke(this, new LinearStateEventArgs(_current, LinearStateEventType.Resume));
    }
    /// <summary>
    /// 현재 상태를 <see cref="StateEnd"/> 합니다.
    /// <para><see cref="InvalidOperationException"/> : <see cref="Initialized"/> 값이 <see cref="false"/> 입니다.</para>
    /// </summary>
    /// <exception cref="InvalidOperationException"></exception>
    public void End()
    {
        if (!Initialized)
            throw new InvalidOperationException($"초기화되지 않은 {this}를 End 했습니다.");
        Suspended = false;
        Initialized = false;
        StateEnd?.Invoke(this, new LinearStateEventArgs(_current, LinearStateEventType.End));
        StateChanged?.Invoke(this, new LinearStateEventArgs(_current, LinearStateEventType.End));
    }
    /// <summary>
    /// 현재 상태를 <see cref="StateStart"/> 합니다.
    /// <para><see cref="InvalidOperationException"/> : <see cref="Initialized"/> 값이 <see cref="true"/> 입니다.</para>
    /// </summary>
    /// <exception cref="InvalidOperationException"></exception>
    public void Start(T state)
    {
        if (Initialized)
            throw new InvalidOperationException($"초기화된 {this}를 Start 했습니다.");
        _current = state;
        Initialized = true;
        StateStart?.Invoke(this, new LinearStateEventArgs(_current, LinearStateEventType.Start));
        StateChanged?.Invoke(this, new LinearStateEventArgs(_current, LinearStateEventType.Start));
    }
    /// <summary>
    /// 현재 상태를 <see cref="StateEnd"/> 하고, 새로운 상태를 <see cref="StateStart"/> 합니다.
    /// <para><see cref="Initialized"/> 값이 <see cref="false"/> 이면, <see cref="Current"/> 상태에 대한 <see cref="StateEnd"/> 이벤트를 발생시키지 않습니다.</para>
    /// </summary>
    /// <param name="newState">새로 시작할 <typeparamref name="T"/> 상태입니다.</param>
    public void Change(T newState)
    {
        if (Initialized)
        {
            Suspended = false;
            Initialized = false;
            StateEnd?.Invoke(this, new LinearStateEventArgs(_current, LinearStateEventType.End));
            StateChanged?.Invoke(this, new LinearStateEventArgs(_current, LinearStateEventType.End));
        }
        _current = newState;
        Initialized = true;
        StateStart?.Invoke(this, new LinearStateEventArgs(_current, LinearStateEventType.Start));
        StateChanged?.Invoke(this, new LinearStateEventArgs(_current, LinearStateEventType.Start));
    }
    /// <summary>
    /// 이 이벤트를 제외한 모든 상태 변경 이벤트 발생 직후에 실행됩니다.
    /// </summary>
    public event LinearStateEventHandler StateChanged;
    /// <summary>
    /// 이 이벤트는 <see cref="Suspend"/> 에 의해 실행됩니다.
    /// </summary>
    public event LinearStateEventHandler StateSuspend;
    /// <summary>
    /// 이 이벤트는 <see cref="Resume"/> 에 의해 실행됩니다.
    /// </summary>
    public event LinearStateEventHandler StateResume;
    /// <summary>
    /// 이 이벤트는 <see cref="Change(T)"/> 에 의해 실행됩니다.
    /// </summary>
    public event LinearStateEventHandler StateStart;
    /// <summary>
    /// 이 이벤트는 <see cref="Change(T)"/> 에 의해 실행됩니다.
    /// </summary>
    public event LinearStateEventHandler StateEnd;
    public delegate void LinearStateEventHandler(object sender, LinearStateEventArgs e);
    public class LinearStateEventArgs
    {
        public LinearStateEventArgs(T whichState, LinearStateEventType eventType)
        {
            State = whichState;
            EventType = eventType;
        }
        public T State { get; private set; }
        public LinearStateEventType EventType { get; private set; }
    }
}
```