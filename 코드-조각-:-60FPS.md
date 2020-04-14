```C#
using System;
using System.Diagnostics;
using System.Drawing;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace WindowsFormsApp2
{
    public partial class UserControl1 : UserControl
    {
        volatile bool IsRunning = true;
        double Fps = 0.0;
        public UserControl1()
        {
            InitializeComponent();
            if (DesignMode)
                IsRunning = false;
        }

        void Tick()
        {

        }
        void Render()
        {
            var form = this.FindForm();
            if (form != null)
                form.Text = $"{Fps}";
            Invalidate();
        }

        protected override void OnPaintBackground(PaintEventArgs e)
        {
            /**/
        }

        BufferedGraphics Buffer = null;
        Size BufferSize = new Size(0, 0);

        protected override void OnPaint(PaintEventArgs e)
        {
            if (Buffer == null || BufferSize != ClientSize)
            {
                Buffer = BufferedGraphicsManager.Current.Allocate(e.Graphics, ClientRectangle);
                BufferSize = ClientSize;
            }
            Graphics g = Buffer.Graphics;

            g.Clear(Color.Black);

            Buffer.Render(e.Graphics);
        }

        void GameLoop()
        {
            Stopwatch gameLoopTicks = Stopwatch.StartNew();
            long lastTime = gameLoopTicks.ElapsedTicks;
            double amountOfTicks = 60.0;
            double ns = 100000/amountOfTicks;
            double delta = 0;
            long timer = gameLoopTicks.ElapsedMilliseconds;
            int frames = 0;
            while (IsRunning)
            {
                long now = gameLoopTicks.ElapsedTicks;
                delta += (now - lastTime) / ns;
                lastTime = now;
                while (delta >= 1)
                {
                    this.Invoke(new Action(() => Tick()));
                    frames++;
                    delta--;
                }

                if (gameLoopTicks.ElapsedMilliseconds - timer > 1000)
                {
                    timer += 1000;
                    Fps = frames / amountOfTicks;
                    this.Invoke(new Action(() => Render()));
                    frames = 0;
                }
            }
        }

        private void UserControl1_Load(object sender, EventArgs e)
        {
            Task.Run(new Action(() => GameLoop()));
        }

    }
}
```