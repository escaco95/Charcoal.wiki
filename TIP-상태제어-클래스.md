소스 분할
Player.cs
Player.Events.cs 이벤트 나열
Player.Properties.cs 속성 나열
PlayerEnums.cs 관련 Enums

이벤트 작성
```C#
        /// <summary>
        /// Occurs when the playback of a media is finished.
        /// </summary>
        /// <since_tizen> 3 </since_tizen>
        public event EventHandler<EventArgs> PlaybackCompleted;
```

속성 작성
```C#
       /// <summary>
        /// Gets the native handle of the player.
        /// </summary>
        /// <value>An IntPtr that contains the native handle of the player.</value>
        /// <exception cref="ObjectDisposedException">The player has already been disposed of.</exception>
        /// <since_tizen> 3 </since_tizen>
        public IntPtr Handle
        {
            get
            {
                ValidateNotDisposed();
                return _handle.DangerousGetHandle();
            }
        }

public float AudioPitch
        {
            get
            {
                ValidateNotDisposed();
                AudioOffload.CheckDisabled();

                if (AudioPitchEnabled == false)
                {
                    throw new InvalidOperationException("An audio pitch is not enabled.");
                }

                NativePlayer.GetAudioPitch(Handle, out var value).
                    ThrowIfFailed(this, "Failed to get the audio pitch");

                return value;
            }

            set
            {
                ValidateNotDisposed();
                AudioOffload.CheckDisabled();

                if (AudioPitchEnabled == false)
                {
                    throw new InvalidOperationException("An audio pitch is not enabled.");
                }

                if (value < 0.5F || 2.0F < value)
                {
                    throw new ArgumentOutOfRangeException(nameof(value), value, "Valid value is 0.5 to 2.0");
                }

                NativePlayer.SetAudioPitch(Handle, value).ThrowIfFailed(this, "Failed to set the audio pitch");
            }
```


보다 위 계층, 객체의 상태 평가
```C#
        internal void ValidatePlayerState(params PlayerState[] desiredStates)
        {
            Debug.Assert(desiredStates.Length > 0);

            ValidateNotDisposed();

            var curState = State;
            if (curState.IsAnyOf(desiredStates))
            {
                return;
            }

            throw new InvalidOperationException($"The player is not in a valid state. " +
                $"Current State : { curState }, Valid State : { string.Join(", ", desiredStates) }.");
        }
```

Enum에 대한 ~중에 하나인가 평가 (상태 Enum)
```C#
    internal static class PlayerStateExtensions
    {
        internal static bool IsAnyOf(this PlayerState thisState, params PlayerState[] states)
        {
            return Array.IndexOf(states, thisState) != -1;
        }
    }

```

최하~최상 계층 Disposal 지원
```C#
        #region Dispose support
        private bool _disposed;

        /// <summary>
        /// Releases all resources used by the current instance.
        /// </summary>
        /// <since_tizen> 3 </since_tizen>
        public void Dispose()
        {
            Dispose(true);
            GC.SuppressFinalize(this);
        }

        /// <summary>
        /// Releases the unmanaged resources used by the <see cref="Player"/>.
        /// </summary>
        /// <param name="disposing">
        /// true to release both managed and unmanaged resources; false to release only unmanaged resources.
        /// </param>
        [EditorBrowsable(EditorBrowsableState.Never)]
        protected virtual void Dispose(bool disposing)
        {
            if (_disposed)
            {
                return;
            }

            if (disposing)
            {
                ReplaceDisplay(null);

                if (_source != null)
                {
                    try
                    {
                        _source.DetachFrom(this);
                        _source = null;
                    }
                    catch (Exception e)
                    {
                        Log.Error(PlayerLog.Tag, e.ToString());
                    }
                }

                if (_handle != null)
                {
                    _handle.Dispose();
                    _disposed = true;
                }
            }
        }

        internal void ValidateNotDisposed()
        {
            if (_disposed)
            {
                Log.Warn(PlayerLog.Tag, "player was disposed");
                throw new ObjectDisposedException(nameof(Player));
            }
        }

        internal bool IsDisposed => _disposed;
        #endregion
```

최상계층의 Public Methods는 #region Methods에 작성.
Validation 생활화.
상태에 구애받지 않는 경우 DisposeValidation.
상태에 구애받는 동작인 경우 StateValidation.

```C#
        /// <summary>
        /// Removes the subtitle path.
        /// </summary>
        /// <remarks>The player must be in the <see cref="PlayerState.Idle"/> state.</remarks>
        /// <exception cref="ObjectDisposedException">The player has already been disposed of.</exception>
        /// <exception cref="InvalidOperationException">The player is not in the valid state.</exception>
        /// <since_tizen> 3 </since_tizen>
        public void ClearSubtitle()
        {
            ValidatePlayerState(PlayerState.Idle);

            NativePlayer.SetSubtitlePath(Handle, null).
                ThrowIfFailed(this, "Failed to clear the subtitle of the player");
        }

//비동기 작업의 경우 Async 접미사 & async await 패턴 사용
        public async Task SetPlayPositionAsync(int position, bool accurate)
        {
            ValidatePlayerState(PlayerState.Ready, PlayerState.Playing, PlayerState.Paused);

            await SetPlayPosition(position, accurate, false);
        }

```