```C#
// Copyright (c) 2019 최선웅
// Distributed under the BSD License, Version 1.0.
using System.Collections.Generic;

namespace Forge.Elements
{
    public enum ForgeElementType { Unknown = 0, None = Unknown, Object, Array, String }
    public abstract class ForgeElement
    {
        public ForgeElementType ElementType { get; protected set; }
        //public abstract ForgeElement FromXml(XmlElement element);
        //public abstract XmlElement ToXml();
    }

    public class ForgeObject : ForgeElement
    {
        public Dictionary<string, ForgeElement> Tuples { get; protected set; }
        public ForgeObject()
        {
            ElementType = ForgeElementType.Object;
            Tuples = new Dictionary<string, ForgeElement>();
        }
    }

    public class ForgeList : ForgeElement
    {
        public List<ForgeElement> Items { get; protected set; }
        public ForgeList()
        {
            ElementType = ForgeElementType.Array;
            Items = new List<ForgeElement>();
        }
    }

    public class ForgeString : ForgeElement
    {
        public string Value { get; set; }
        public ForgeString()
        {
            ElementType = ForgeElementType.String;
            Value = string.Empty;
        }
    }

}

namespace Forge.Xml
{
    public class ForgeParser
    {

    }
}
```