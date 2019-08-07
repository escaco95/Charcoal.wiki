```C#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

    /// <summary>
    /// 모든 버전의 옵션 파일에 대응할 수 있는 파일 ↔ 메모리 자료구조입니다.
    /// </summary>
    public class OptionFile
    {
        /// <summary>
        /// 기본 카테고리로 쓰라고 제공한 문자열 상수값입니다. 반드시 이걸 사용하지 않아도 상관없습니다.
        /// </summary>
        public static string DefaultCategory = "Default";
        /// <summary>
        /// [카테고리]+키 값으로부터 옵션 값을 얻어낼 수 있는 딕셔너리입니다.
        /// </summary>
        protected Dictionary<string, string> CategoryAndKeyToValue = new Dictionary<string, string>();
        /// <summary>
        /// [카테고리]+키 값으로부터 카테고리 이름을 얻어낼 수 있는 딕셔너리입니다.
        /// </summary>
        protected Dictionary<string, string> CategoryAndKeyToCategory = new Dictionary<string, string>();
        /// <summary>
        /// [카테고리]+키 값으로부터 키 이름을 얻어낼 수 있는 딕셔너리입니다.
        /// </summary>
        protected Dictionary<string, string> CategoryAndKeyToKey = new Dictionary<string, string>();
        /// <summary>
        /// [카테고리] 값으로부터 해당 카테고리에 포함된 옵션의 개수를 추적할 수 있는 딕셔너리입니다.
        /// </summary>
        protected Dictionary<string, int> CategoryToRefCount = new Dictionary<string, int>();

        /// <summary>
        /// 이 옵션 파일에 저장된 옵션이 몇 개인지를 반환합니다.
        /// </summary>
        public int Count()
        {
            return CategoryAndKeyToValue.Count;
        }
        /// <summary>
        /// [카테고리]에 저장된 옵션이 몇 개인지를 반환합니다.
        /// </summary>
        public int Count(string category)
        {
            // 우선, 카테고리가 존재하는지부터 확인하고.
            // 존재 여부에 따라 0을 반환할 것인지, 내용을 반환할 것인지 결정합니다.
            return (ContainsCategory(category)) ? CategoryToRefCount[category] : 0;
        }
        /// <summary>
        /// 이 옵션 파일이 [카테고리]를 포함하고 있는지의 여부를 반환합니다.
        /// </summary>
        public bool ContainsCategory(string category)
        {
            return CategoryToRefCount.ContainsKey(category);
        }
        /// <summary>
        /// 이 옵션 파일이 키를 포함하고 있는지의 여부를 반환합니다.
        /// </summary>
        public bool ContainsKey(string category, string key)
        {
            return CategoryAndKeyToValue.ContainsKey(CombineCategoryAndKey(category, key));
        }
        /// <summary>
        /// (고속처리를 위한 내부기능)이 옵션 파일이 키를 포함하고 있는지의 여부를 반환합니다.
        /// </summary>
        private bool ContainsKey(string categoryAndKey)
        {
            return CategoryAndKeyToValue.ContainsKey(categoryAndKey);
        }
        public int GetInt(string category, string key, int defaultValue = 0)
        {
            string categoryAndKey = CombineCategoryAndKey(category, key);
            if (!ContainsKey(categoryAndKey))
                return defaultValue;
            int result;
            return (int.TryParse(CategoryAndKeyToValue[categoryAndKey], out result)) ? result : defaultValue;
        }
        public bool GetBool(string category, string key, bool defaultValue = false)
        {
            string categoryAndKey = CombineCategoryAndKey(category, key);
            if (!ContainsKey(categoryAndKey))
                return defaultValue;
            bool result;
            return (bool.TryParse(CategoryAndKeyToValue[categoryAndKey], out result)) ? result : defaultValue;
        }
        public double GetDouble(string category, string key, double defaultValue = 0.0)
        {
            string categoryAndKey = CombineCategoryAndKey(category, key);
            if (!ContainsKey(categoryAndKey))
                return defaultValue;
            double result;
            return (double.TryParse(CategoryAndKeyToValue[categoryAndKey], out result)) ? result : defaultValue;
        }
        /// <summary>
        /// 옵션 파일의 옵션값을 반환받습니다. 옵션값이 없었을 경우 defaultValue를 반환합니다.
        /// </summary>
        public string Get(string category, string key, string defaultValue = "")
        {
            string categoryAndKey = CombineCategoryAndKey(category, key);
            return (ContainsKey(categoryAndKey)) ? CategoryAndKeyToValue[categoryAndKey] : defaultValue;
        }
        public void SetInt(string category, string key, int value) { Set(category, key, value.ToString()); }
        public void SetBool(string category, string key, bool value) { Set(category, key, value.ToString()); }
        public void SetDouble(string category, string key, double value) { Set(category, key, value.ToString()); }
        /// <summary>
        /// 옵션 파일의 옵션값을 설정합니다.
        /// </summary>
        public void Set(string category, string key, string value)
        {
            string categoryAndKey = CombineCategoryAndKey(category, key);
            if (ContainsKey(categoryAndKey))
                CategoryAndKeyToValue[categoryAndKey] = value;
            else
            {
                CategoryAndKeyToValue.Add(categoryAndKey, value);
                CategoryAndKeyToCategory.Add(categoryAndKey, category);
                CategoryAndKeyToKey.Add(categoryAndKey, key);
                CategoryAddRefCount(category);
            }
        }
        /// <summary>
        /// 옵션 파일의 옵션값을 제거합니다.
        /// </summary>
        /// <exception cref="KeyNotFoundException"/>
        public void Remove(string category, string key)
        {
            string categoryAndKey = CombineCategoryAndKey(category, key);
            if (!ContainsKey(categoryAndKey))
                throw new KeyNotFoundException("삭제할 키가 존재하지 않습니다.");
            CategoryAndKeyToValue.Remove(categoryAndKey);
            CategoryAndKeyToCategory.Remove(categoryAndKey);
            CategoryAndKeyToKey.Remove(categoryAndKey);
            CategoryReduceRefCount(category);
        }
        /// <summary>
        /// 옵션 파일의 내용을 비웁니다.
        /// </summary>
        public void Clear()
        {
            CategoryAndKeyToValue.Clear();
            CategoryAndKeyToCategory.Clear();
            CategoryAndKeyToKey.Clear();
            CategoryToRefCount.Clear();
        }
        /// <summary>
        /// 주어진 문자열 경로로부터 옵션 파일을 읽어들입니다.
        /// </summary>
        public void Read(string fileName)
        {
            OptionFile _temp = new OptionFile();
            try
            {
                string[] _inputBuffer = System.IO.File.ReadAllLines(fileName);
                // 기본 카테고리는 DefaultCategory 입니다. (생략된 카테고리에 대한 모든 처리 = DefaultCategory로 분류)
                string _lastCategory = DefaultCategory;
                // 버퍼를 줄 단위로 읽어들이면서 분석합니다.
                foreach (var __input in _inputBuffer)
                {
                    // 첫 번째 문자가 [로 시작했을 때, 이 줄이 카테고리인지 확인합니다.
                    int __delimOpenIndex = __input.IndexOf('[');
                    if (__delimOpenIndex == 0)
                    {
                        int __delimCloseIndex = __input.IndexOf(']');
                        if (__delimCloseIndex > __delimOpenIndex)
                        {
                            _lastCategory = __input.Substring(1, __delimCloseIndex - 1);
                            continue;
                        }
                    }
                    // 이 줄이 카테고리가 아니었을 경우, '=' 문자를 포함하고 있는지 확인합니다.
                    int __eqIndex = __input.IndexOf('=');
                    if (__eqIndex < 0)
                        continue;
                    string __key = __input.Substring(0, __eqIndex);
                    string __value = __input.Substring(__eqIndex + 1, __input.Length - __eqIndex - 1);
                    _temp.Set(_lastCategory, __key, __value);
                }
            }
            catch { return; }
            // 얕은 복사를 수행합니다.
            CategoryAndKeyToCategory = _temp.CategoryAndKeyToCategory;
            CategoryAndKeyToKey = _temp.CategoryAndKeyToKey;
            CategoryAndKeyToValue = _temp.CategoryAndKeyToValue;
            CategoryToRefCount = _temp.CategoryToRefCount;
        }
        /// <summary>
        /// 현재 옵션 파일을 주어진 경로에 작성합니다.
        /// </summary>
        public void Write(string fileName)
        {
            // 아웃풋 버퍼입니다.
            List<string> _outputBuffer = new List<string>();
            // 카테고리별로 분류되지 않은 '옵션'들을 카테고리 단위로 분류하기 위한 자료구조입니다.
            Dictionary<string, List<string>> _categorizedValues = new Dictionary<string, List<string>>();
            SortOptionsInto(_categorizedValues);
            // 여기까지 도달했다면, 모든 옵션들은 카테고리 별로 분류되어 _categorizedValues 안에 들어있게 됩니다.
            // 분류된 내용을 아웃풋 버퍼에 순차 기록합니다.
            foreach (var alignedtuple in _categorizedValues)
            {
                _outputBuffer.Add("[" + alignedtuple.Key + "]");
                foreach (var ___categoryAndKey in alignedtuple.Value)
                {
                    var ___key = CategoryAndKeyToKey[___categoryAndKey];
                    var ___value = CategoryAndKeyToValue[___categoryAndKey];
                    _outputBuffer.Add(___key + "=" + ___value);
                }
            }
            // 아웃풋 버퍼가 완성되었으므로, 파일에 Write합니다.
            System.IO.File.WriteAllLines(fileName, _outputBuffer);
        }
        /// <summary>
        /// 문자열로 만듭니다.
        /// </summary>
        public override string ToString()
        {
            // 아웃풋 버퍼입니다.
            string _outputBuffer = string.Empty;
            // 카테고리별로 분류되지 않은 '옵션'들을 카테고리 단위로 분류하기 위한 자료구조입니다.
            Dictionary<string, List<string>> _categorizedValues = new Dictionary<string, List<string>>();
            SortOptionsInto(_categorizedValues);
            // 여기까지 도달했다면, 모든 옵션들은 카테고리 별로 분류되어 _categorizedValues 안에 들어있게 됩니다.
            // 분류된 내용을 아웃풋 버퍼에 순차 기록합니다.
            foreach (var alignedtuple in _categorizedValues)
            {
                _outputBuffer += "[" + alignedtuple.Key + "]\r\n";
                foreach (var ___categoryAndKey in alignedtuple.Value)
                {
                    var ___key = CategoryAndKeyToKey[___categoryAndKey];
                    var ___value = CategoryAndKeyToValue[___categoryAndKey];
                    _outputBuffer += ___key + "=" + ___value + "\r\n";
                }
            }
            // 아웃풋 버퍼가 완성되었으므로, 반환합니다.
            return _outputBuffer;
        }

        private void SortOptionsInto(Dictionary<string, List<string>> dest)
        {
            foreach (var tuple in CategoryAndKeyToValue)
            {
                // 튜플의 카테고리를 구합니다.
                string __tuplecategory = CategoryAndKeyToCategory[tuple.Key];
                // 분류 리스트에 삽입합니다.
                if (!dest.ContainsKey(__tuplecategory))
                    dest.Add(__tuplecategory, new List<string>());
                dest[__tuplecategory].Add(tuple.Key);
            }
        }
        private void CategoryAddRefCount(string category)
        {
            if (ContainsCategory(category))
                CategoryToRefCount[category]++;
            else
                CategoryToRefCount.Add(category, 1);
        }
        private void CategoryReduceRefCount(string category)
        {
            int refCount = CategoryToRefCount[category] - 1;
            if (refCount > 0)
                CategoryToRefCount[category] = refCount;
            else
                CategoryToRefCount.Remove(category);
        }
        private string CombineCategoryAndKey(string category, string key) { return category + "::" + key; }
    }
```