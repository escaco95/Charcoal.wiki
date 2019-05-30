```C#
        protected void CloneFrom(WorkspaceTheme source)
        {
            FieldInfo[] fis = GetType().GetFields(BindingFlags.Public | BindingFlags.Instance);
            foreach (var fi in fis)
                fi.SetValue(this, fi.GetValue(source));
        }
```