## 序列化

序列化就是把对象转换为字节序列的过程

反序列化就是指把字节序列恢复为对象的过程。

## 使用方式

引入maven依赖

```xml
<dependency>
    <groupId>com.esotericsoftware</groupId>
    <artifactId>kryo</artifactId>
    <version>4.0.2</version>
</dependency>
```

需要注意的是，由于kryo使用了较高版本的asm，可能会与业务现有依赖的asm产生冲突，这是一个比较常见的问题。只需将依赖改成，在这个 shaded 的版本里，Kryo 的作者复制了一份高版本的 asm，集成到了 Kryo 内部（作者修改了 asm 类的包名，所以和原来的 asm 就不会再冲突了）：

```xml
<dependency>
    <groupId>com.esotericsoftware</groupId>
    <artifactId>kryo-shaded</artifactId>
    <version>4.0.2</version>
</dependency>
```

快速入门

```java
public class HelloKryo {
    static public class SomeClass {
        String value;
    }
    static public void main (String[] args) throws Exception {
        Kryo kryo = new Kryo();
        kryo.register(SomeClass.class);
        
        SomeClass object = new SomeClass();
        object.value = "Hello Kryo!";

        // writeClassAndObject/readClassAndObject
        Output output = new Output(2048, 4096);
        kryo.writeClassAndObject(output, object);
        output.flush();
        System.out.println(output.toBytes().length);
        for(byte i : output.toBytes()){
            System.out.print(i + " ");
        }
        System.out.println();

        Input input = new Input(output.toBytes());
        System.out.println(((SomeClass)kryo.readClassAndObject(input)).value);
    }
}
```
