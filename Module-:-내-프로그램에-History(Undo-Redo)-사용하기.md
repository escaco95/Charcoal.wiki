# 소스 코드
```C#
using System.Collections.Generic;

public abstract class ProgramTask
{
    public abstract void Do();
    public override abstract string ToString();
}

public abstract class HistorizedProgramTask : ProgramTask
{
    public override abstract void Do();
    public abstract void Redo();
    public abstract void Undo();
}

public class HistorizedProgramTaskCollection
{
    List<HistorizedProgramTask> UndoTasks = new List<HistorizedProgramTask>();
    List<HistorizedProgramTask> RedoTasks = new List<HistorizedProgramTask>();
    public bool Undoable { get { return UndoTasks.Count > 0; } }
    public bool Redoable { get { return RedoTasks.Count > 0; } }
    public HistorizedProgramTask UndoTask { get { return (Undoable) ? UndoTasks[0] : null; } }
    public HistorizedProgramTask RedoTask { get { return (Redoable) ? RedoTasks[0] : null; } }
    public void Undo()
    {
        if (!Undoable)
            throw new System.InvalidOperationException("HistorizedProgramTaskCollection.Undoable was 'false'");
        HistorizedProgramTask task = UndoTasks[0];
        UndoTasks.RemoveAt(0);
        RedoTasks.Insert(0,task);
        task.Undo();
    }
    public void Redo()
    {
        if (!Redoable)
            throw new System.InvalidOperationException("HistorizedProgramTaskCollection.Redoable was 'false'");
        HistorizedProgramTask task = RedoTasks[0];
        RedoTasks.RemoveAt(0);
        UndoTasks.Insert(0, task);
        task.Redo();
    }
    public void Do(HistorizedProgramTask task)
    {
        RedoTasks.Clear();
        UndoTasks.Insert(0, task);
        task.Do();
    }
}

```
# 해당 시스템을 사용하기로 결정했을 경우...
```C#
/*프로그램의 모든 '복구(되돌리기/다시하기) 가능한' 작업은*/ HistorizedProgramTask /*클래스로부터 확장되어야 합니다.*/
/*불가역적인 모든 작업은*/ ProgramTask /*를 확장하거나, 일반적 코드로 작성하면 됩니다.*/
```
## Example Usage of Extending HistorizedProgramTask
```C#
using System;

namespace _20190905
{
    class MyAppAddButton : HistorizedProgramTask
    {
        public string ButtonText;
        private System.Windows.Forms.Button Button = null;
        public System.Windows.Forms.Form ButtonParent;
        public EventHandler ButtonEventHandler;
        public override void Redo()
        {
            ButtonParent.Controls.Add(Button);
        }

        public override string ToString()
        {
            return $"버튼 \"{ButtonText}\" 추가";
        }

        public override void Undo()
        {
            ButtonParent.Controls.Remove(Button);
        }

        public override void Do()
        {
            Button = new System.Windows.Forms.Button();
            Button.Text = ButtonText;
            Button.Bounds = new System.Drawing.Rectangle(100, 100, 100, 100);
            Button.Click += ButtonEventHandler;
            ButtonParent.Controls.Add(Button);
        }
    }
    class MyAppButtonMove : HistorizedProgramTask
    {
        public System.Windows.Forms.Button Button;
        private System.Drawing.Point PrevPoint;
        public System.Drawing.Point MoveTo;
        public override void Redo()
        {
            Button.Location = MoveTo;
        }

        public override string ToString()
        {
            return $"버튼 \"{Button.Text}\" ({MoveTo.X},{MoveTo.Y}) 좌표로 이동";
        }

        public override void Undo()
        {
            Button.Location = PrevPoint;
        }

        public override void Do()
        {
            PrevPoint = Button.Location;
            Button.Location = MoveTo;
        }
    }
}

```
## Example Usage of Undo/Redo ProgramTask using HistorizedProgramTaskCollection
```C#
using System;
using System.Windows.Forms;

namespace _20190905
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        HistorizedProgramTaskCollection History = new HistorizedProgramTaskCollection();

        private void 버튼추가ToolStripMenuItem_Click(object sender, EventArgs e)
        {
            History.Do(new MyAppAddButton() { ButtonText = "ㅁㄴㅇㄹ", ButtonParent = this,ButtonEventHandler = BtnClick});
        }

        private void BtnClick(object sender, EventArgs e)
        {
            var btn = sender as Button;
            var r = new Random();
            History.Do(new MyAppButtonMove() { Button = btn, MoveTo = new System.Drawing.Point(50 + r.Next() % 500, 50 + r.Next() % 500) });
        }

        private void 다시ToolStripMenuItem_Click(object sender, EventArgs e)
        {
            if (History.Redoable)
                History.Redo();
        }

        private void 빠꾸ToolStripMenuItem_Click(object sender, EventArgs e)
        {
            if (History.Undoable)
                History.Undo();
        }

        private void 편집ToolStripMenuItem_DropDownOpening(object sender, EventArgs e)
        {
            TopMenuEditRedo.Enabled = History.Redoable;
            TopMenuEditRedo.Text = (TopMenuEditRedo.Enabled) ? $"작업 '{History.RedoTask}' 다시 실행" : "다시 실행";
            TopMenuEditUndo.Enabled = History.Undoable;
            TopMenuEditUndo.Text = (TopMenuEditUndo.Enabled) ? $"작업 '{History.UndoTask}' 되돌리기" : "되돌리기";
        }
    }
}

```