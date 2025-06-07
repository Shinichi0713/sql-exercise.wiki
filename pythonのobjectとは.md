pythonのクラス継承時に指定する `object` とは、**Pythonにおける「新しいスタイルのクラス（new-style class）」を明示的に継承している**ことを意味します。

---

## 詳細解説

### 1. `object` とは？

- Pythonのすべてのクラスの祖先（ルート）となる**組み込みの基本クラス**です。
- すべての型やクラスは、最終的には `object` を継承しています。

### 2. なぜ `object` を明示的に書くのか？

#### Python 2 の場合

- Python 2 では、`object` を継承するかどうかでクラスの動作が変わります。
- `class Foo:` だと「古いスタイルのクラス（old-style class）」になり、  
  `class Foo(object):` だと「新しいスタイルのクラス（new-style class）」になります。
- new-style class の方が多くの便利な機能（プロパティ、デスクリプタ、MROなど）を持っています。

#### Python 3 の場合

- Python 3 では、**すべてのクラスは暗黙的に `object` を継承**します。
- つまり、`class Foo:` と書いても `class Foo(object):` と同じ意味になります。
- そのため、Python 3 では `object` を明示的に書く必要はありません（ただし、書いても問題ありません）。

### 3. まとめ

- `object` を継承することで、そのクラスが「新しいスタイルのクラス」になります。
- Python 3 では省略しても同じですが、Python 2 との互換性や慣習で書かれることがあります。

---

## 例

```python
# Python 3 ではどちらも同じ
class A:
    pass

class B(object):
    pass
```

---

## 実用上のポイント

- **Python 3 だけを使う場合は省略OK**（`class OUActionNoise:` で良い）
- **Python 2 との互換性が必要な場合や、明示的に書きたい場合は `object` を継承**

---
