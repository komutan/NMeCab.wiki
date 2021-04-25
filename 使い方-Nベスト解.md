ここまでの解説では、Taggerインスタンスの `Parse(string sentence)` メソッドにより、最も確からしい形態素解析結果だけを取得していました。
Taggerインスタンスの `ParseNBest(string sentence)` メソッドを使うと、確からしい順番に複数の形態素解析結果を取得できます。
結果はイテレータで、内部の取得処理は遅延実行されます。
下のサンプルでは、LinqのTakeにより上位5件の結果を取得し表示しています。

サンプルコード:
``` csharp
using System;
using System.Linq;
using NMeCab.Specialized;

class Program
{
    static void Main()
    {
        using (var tagger = MeCabIpaDicTagger.Create())
        {
            var results = tagger.ParseNBest("皇帝の新しい心"); // Nベスト解を取得
            foreach (var nodes in results.Take(5)) // 上位から5件までの解を処理
            {
                foreach (var node in nodes) // 形態素ノード配列を順に処理
                {
                    Console.WriteLine($"表層形：{node.Surface}");
                    Console.WriteLine($"読み　：{node.Reading}");
                    Console.WriteLine($"品詞　：{node.PartsOfSpeech}");
                    Console.WriteLine();
                }

                Console.WriteLine("----");
            }
        }
    }
}
```