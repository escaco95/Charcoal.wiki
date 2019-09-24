### 2019.09.25
```C#
using Newtonsoft.Json;
using Newtonsoft.Json.Linq;
using System;
using System.Collections.Generic;
using System.Drawing;
using System.IO;
using System.Linq;
using System.Text;
using System.Windows.Forms;

namespace Tests.Modules
{
    class FrameViewerV1 : WeifenLuo.WinFormsUI.Docking.DockContent
    {
        private System.Windows.Forms.PictureBox PictureBox;
        private System.ComponentModel.IContainer components;
        private System.Windows.Forms.ContextMenuStrip CM;
        private System.Windows.Forms.ToolStripMenuItem CMOriginal;
        private System.Windows.Forms.ToolStripSeparator toolStripMenuItem1;
        private System.Windows.Forms.ToolStripMenuItem CMOtherNotation;
        int RefFrame = 0;
        string NotationWorkspaceName = string.Empty;
        private System.Windows.Forms.ToolStripMenuItem CMNone;
        private System.Windows.Forms.ToolStripMenuItem mscocoToolStripMenuItem;
        private ToolStripMenuItem mscocomergedToolStripMenuItem;
        string SessionPath;
        public void InitializeSessionInfo(Dictionary<string, object> sessionInfo)
        {
            SessionPath = (string)sessionInfo["SESSION.PATH"];
        }
        private class Annotation
        {
            public string Text;
            public RectangleF Box;
            public List<List<PointF>> Polygons = new List<List<PointF>>();
            public int Id = -1;
        }
        List<Annotation> Annotations = null;
        public void Navigate(int frame)
        {
            RefFrame = frame;
            Annotations = null;
            if (!string.IsNullOrEmpty(NotationWorkspaceName))
            {
                var properDetectionInfoPath = $"{SessionPath}\\{NotationWorkspaceName}\\{RefFrame}.json";

                if (File.Exists(properDetectionInfoPath))
                {
                    try
                    {
                        JArray EntryBase = null;
                        using (StreamReader file = File.OpenText(properDetectionInfoPath))
                        using (JsonTextReader reader = new JsonTextReader(file))
                        {
                            EntryBase = (JArray)JToken.ReadFrom(reader);
                        }
                        var annotations = new List<Annotation>();
                        foreach (var token in EntryBase)
                        {
                            JObject annotation = (JObject)token;
                            JArray box = (JArray)annotation["box"];
                            JValue label = (JValue)annotation["label"];
                            JValue id = null;
                            if (annotation.ContainsKey("id"))
                                id = (JValue)annotation["id"];
                            JArray polygons = (JArray)annotation["polygons"];

                            Annotation annot = new Annotation();
                            if (id == null)
                                annot.Text = label.Value.ToString();
                            else
                            {
                                annot.Id = int.Parse(id.Value.ToString());
                                annot.Text = $"[{id.Value}] : {label.Value}";
                            }
                            var top = float.Parse(((JValue)box[0]).Value.ToString());
                            var left = float.Parse(((JValue)box[1]).Value.ToString());
                            var bottom = float.Parse(((JValue)box[2]).Value.ToString());
                            var right = float.Parse(((JValue)box[3]).Value.ToString());
                            annot.Box = new RectangleF(left, top, right - left, bottom - top);

                            foreach (var polytoken in polygons)
                            {
                                var polygon = new List<PointF>();
                                JArray poly = (JArray)polytoken;
                                foreach (var pointtoken in poly)
                                {
                                    JArray points = (JArray)pointtoken;
                                    var x = float.Parse(((JValue)points[0]).Value.ToString());
                                    var y = float.Parse(((JValue)points[1]).Value.ToString());
                                    polygon.Add(new PointF(x, y));
                                }
                                annot.Polygons.Add(polygon);
                            }
                            annotations.Add(annot);
                        }
                        Annotations = annotations;
                        Invalidate();
                    }
                    catch
                    {
                        MessageBox.Show("올바른 Json 파일이 아닙니다.", "오류", MessageBoxButtons.OK, MessageBoxIcon.Error);
                    }
                }
            }
        }
        public void FrameLoaded(Image image)
        {
            PictureBox.Image = image;
        }
        public FrameViewerV1()
        {
            InitializeComponent();
        }

        private void InitializeComponent()
        {
            this.components = new System.ComponentModel.Container();
            this.PictureBox = new System.Windows.Forms.PictureBox();
            this.CM = new System.Windows.Forms.ContextMenuStrip(this.components);
            this.CMOriginal = new System.Windows.Forms.ToolStripMenuItem();
            this.toolStripMenuItem1 = new System.Windows.Forms.ToolStripSeparator();
            this.CMOtherNotation = new System.Windows.Forms.ToolStripMenuItem();
            this.CMNone = new System.Windows.Forms.ToolStripMenuItem();
            this.mscocoToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            this.mscocomergedToolStripMenuItem = new System.Windows.Forms.ToolStripMenuItem();
            ((System.ComponentModel.ISupportInitialize)(this.PictureBox)).BeginInit();
            this.CM.SuspendLayout();
            this.SuspendLayout();
            // 
            // PictureBox
            // 
            this.PictureBox.BackColor = System.Drawing.Color.Black;
            this.PictureBox.Dock = System.Windows.Forms.DockStyle.Fill;
            this.PictureBox.Location = new System.Drawing.Point(0, 0);
            this.PictureBox.Name = "PictureBox";
            this.PictureBox.Size = new System.Drawing.Size(606, 502);
            this.PictureBox.SizeMode = System.Windows.Forms.PictureBoxSizeMode.Zoom;
            this.PictureBox.TabIndex = 0;
            this.PictureBox.TabStop = false;
            this.PictureBox.Paint += new System.Windows.Forms.PaintEventHandler(this.PictureBox_Paint);
            // 
            // CM
            // 
            this.CM.Items.AddRange(new System.Windows.Forms.ToolStripItem[] {
            this.CMOriginal,
            this.toolStripMenuItem1,
            this.CMOtherNotation});
            this.CM.Name = "ContextMenu";
            this.CM.Size = new System.Drawing.Size(181, 76);
            this.CM.Opening += new System.ComponentModel.CancelEventHandler(this.CM_Opening);
            // 
            // CMOriginal
            // 
            this.CMOriginal.Name = "CMOriginal";
            this.CMOriginal.Size = new System.Drawing.Size(180, 22);
            this.CMOriginal.Text = "원본 영상(&O)";
            // 
            // toolStripMenuItem1
            // 
            this.toolStripMenuItem1.Name = "toolStripMenuItem1";
            this.toolStripMenuItem1.Size = new System.Drawing.Size(177, 6);
            // 
            // CMOtherNotation
            // 
            this.CMOtherNotation.DropDownItems.AddRange(new System.Windows.Forms.ToolStripItem[] {
            this.CMNone,
            this.mscocoToolStripMenuItem,
            this.mscocomergedToolStripMenuItem});
            this.CMOtherNotation.Name = "CMOtherNotation";
            this.CMOtherNotation.Size = new System.Drawing.Size(180, 22);
            this.CMOtherNotation.Text = "기타 Notation(&A)...";
            // 
            // CMNone
            // 
            this.CMNone.Enabled = false;
            this.CMNone.Name = "CMNone";
            this.CMNone.Size = new System.Drawing.Size(281, 22);
            this.CMNone.Text = "(사용자 정의 Notation 작업 영역 없음)";
            // 
            // mscocoToolStripMenuItem
            // 
            this.mscocoToolStripMenuItem.Name = "mscocoToolStripMenuItem";
            this.mscocoToolStripMenuItem.Size = new System.Drawing.Size(281, 22);
            this.mscocoToolStripMenuItem.Text = "mscoco";
            this.mscocoToolStripMenuItem.Click += new System.EventHandler(this.MscocoToolStripMenuItem_Click);
            // 
            // mscocomergedToolStripMenuItem
            // 
            this.mscocomergedToolStripMenuItem.Name = "mscocomergedToolStripMenuItem";
            this.mscocomergedToolStripMenuItem.Size = new System.Drawing.Size(281, 22);
            this.mscocomergedToolStripMenuItem.Text = "mscoco_merged";
            this.mscocomergedToolStripMenuItem.Click += new System.EventHandler(this.MscocomergedToolStripMenuItem_Click);
            // 
            // FrameViewerV1
            // 
            this.ClientSize = new System.Drawing.Size(606, 502);
            this.Controls.Add(this.PictureBox);
            this.HideOnClose = true;
            this.Name = "FrameViewerV1";
            this.ShowHint = WeifenLuo.WinFormsUI.Docking.DockState.Document;
            this.TabPageContextMenuStrip = this.CM;
            this.Text = "원본 영상";
            ((System.ComponentModel.ISupportInitialize)(this.PictureBox)).EndInit();
            this.CM.ResumeLayout(false);
            this.ResumeLayout(false);

        }

        private void CM_Opening(object sender, System.ComponentModel.CancelEventArgs e)
        {
            CMOriginal.Checked = string.IsNullOrEmpty(NotationWorkspaceName);
            //CMOtherNotation.DropDownItems.Clear();
            //CMOtherNotation.DropDownItems.Add(CMNone);
        }

        private void PictureBox_Paint(object sender, PaintEventArgs e)
        {
            if (Annotations == null)
                return;
            if (PictureBox.Image == null)
                return;
            Random r = new Random(RefFrame);
            Graphics g = e.Graphics;

            var containerWidth = PictureBox.ClientSize.Width;
            var containerHeight = PictureBox.ClientSize.Height;
            var contentWidth = PictureBox.Image.Width;
            var contentHeight = PictureBox.Image.Height;
            float mtpl = 1f * containerWidth / contentWidth;
            if (contentHeight * mtpl > containerHeight)
                mtpl = 1f* containerHeight / contentHeight;

            g.TranslateTransform(containerWidth / 2, containerHeight / 2);
            g.ScaleTransform(mtpl, mtpl);
            g.TranslateTransform(-contentWidth / 2, -contentHeight / 2);
            foreach (var annotation in Annotations)
            {
                if (annotation.Id >= 0)
                    r = new Random(annotation.Id);
                Color c = Color.FromArgb(255, r.Next(0, 256), r.Next(0, 256), r.Next(0, 256));
                foreach (var polygon in annotation.Polygons)
                {
                    g.FillPolygon(new SolidBrush(Color.FromArgb(64, c)), polygon.ToArray());
                    g.DrawPolygon(new Pen(c, 1.0F), polygon.ToArray());
                }
                g.DrawRectangle(new Pen(c, 1.0F) { DashStyle = System.Drawing.Drawing2D.DashStyle.Dash }, annotation.Box.X, annotation.Box.Y, annotation.Box.Width, annotation.Box.Height);
                var font = new Font(Font.FontFamily, Font.Size / mtpl, FontStyle.Bold);
                g.DrawString(annotation.Text, font, new SolidBrush(c), annotation.Box.X, annotation.Box.Y - font.Height - 2);
            }
        }

        private void MscocoToolStripMenuItem_Click(object sender, EventArgs e)
        {
            NotationWorkspaceName = "mscoco";
            Text = NotationWorkspaceName;
            Navigate(RefFrame);
        }

        private void MscocomergedToolStripMenuItem_Click(object sender, EventArgs e)
        {
            NotationWorkspaceName = "mscoco_merged";
            Text = NotationWorkspaceName;
            Navigate(RefFrame);
        }
    }
}
```