该项目是基于springboot构建的项目脚手架，包含了项目开发过程中基础api和语法以及常用组件的封装，部分分支在多个项目中有过生产上实践和运营。
至于安全漏洞问题，这个涉猎不多，没有做过过多研究和实践。

# 版本说明


| 版本   | JDK版本 | 描述 |
 | ------ | ---------- | ---- |
| boot276 | JDK8~JDK17 | 对应springboot-2.7.6版本，最后支持jdk8的版本，但同时做了支持jdk17的升级， 经过多个海内外直播项目生产校验。需要启动脚本配合，后面说明 |
| boot302 | JDK17      | 对应springboot3.0.2版本，根据boot276分支升级而来，目前升级中，还未进行测试 |


# 启动说明

## boot276
需要在启动脚本中打开模块化相关配置， 一份参考的`dockerfile`包含了启动脚本中的一参数
```dockerfile
# 使用 OpenJDK 17镜像作为基础镜像
FROM openjdk:17-jdk-alpine

# 将本地构建好的 JAR 文件复制到容器中
# 这已经在本地运行了 `mvn -U clean package -DskipTests` 并生成了 JAR 文件
COPY game-core/target/game-exec.jar game-exec.jar
COPY k8s/arthas.zip arthas.zip


ENV NACOS_USERNAME=0 \
    NACOS_PASSWORD=0 \
    NACOS_SERVER=0 \
    NACOS_KEY=0 \
    HeapSize=1000m \
    Xms=1000m \
    MetaspaceSize=256m \
    # 允许自己附加的VM参数拼接到最后
    VM_OPTIONS=""


EXPOSE 9107

# 配置启动参数
CMD java -jar \
    -Xmx${HeapSize} -Xms${HeapSize} -XX:MetaspaceSize=${MetaspaceSize} -XX:MaxMetaspaceSize=${MetaspaceSize} \
    -Dspring.profiles.active=local \
    -Ddruid.mysql.usePingMethod=false \
    -Duser.timezone=GMT+08 \
    -DLog4jContextSelector=org.apache.logging.log4j.core.async.AsyncLoggerContextSelector \
    -Dnacos_username=${NACOS_USERNAME} \
    -Dnacos_password=${NACOS_PASSWORD} \
    -Dnacos_server=${NACOS_SERVER} \
    -Dnacos_key=${NACOS_KEY} \
    -XX:+IgnoreUnrecognizedVMOptions \
    -XX:+UseZGC \
    -XX:+HeapDumpOnOutOfMemoryError \
    -XX:HeapDumpPath=logs \
    -XX:+PrintCommandLineFlags \
    -XX:+DisableExplicitGC \
    --add-exports=java.base/sun.nio.ch=ALL-UNNAMED \
    --add-opens=java.base/java.lang=ALL-UNNAMED \
    --add-opens=java.base/java.lang.reflect=ALL-UNNAMED \
    --add-opens=java.base/java.lang.ref=ALL-UNNAMED \
    --add-opens=java.base/java.io=ALL-UNNAMED \
    --add-opens=java.base/java.nio=ALL-UNNAMED \
    --add-opens=java.base/java.net=ALL-UNNAMED \
    --add-opens=java.base/jdk.internal.ref=ALL-UNNAMED \
    --add-opens=java.base/java.math=ALL-UNNAMED \
    --add-opens=java.base/java.security=ALL-UNNAMED \
    --add-opens=java.base/java.text=ALL-UNNAMED \
    --add-opens=java.base/java.time=ALL-UNNAMED \
    --add-opens=java.base/java.util=ALL-UNNAMED \
    --add-opens=java.base/jdk.internal.access=ALL-UNNAMED \
    --add-opens=java.base/jdk.internal.misc=ALL-UNNAMED \
    --add-exports=java.base/sun.reflect.generics.reflectiveObjects=ALL-UNNAMED \
    --add-exports=jdk.unsupported/sun.misc=ALL-UNNAMED \
    --add-exports=java.desktop/sun.awt=ALL-UNNAMED \
    --add-exports=jdk.internal.jvmstat/sun.jvmstat.monitor.event=ALL-UNNAMED \
    --add-exports=jdk.internal.jvmstat/sun.jvmstat.monitor=ALL-UNNAMED \
    --add-exports=java.desktop/sun.swing=ALL-UNNAMED \
    --add-exports=jdk.attach/sun.tools.attach=ALL-UNNAMED \
    --add-opens=java.desktop/javax.swing.plaf.synth=ALL-UNNAMED \
    --add-opens=java.desktop/javax.swing=ALL-UNNAMED \
    --add-opens=java.desktop/javax.swing.plaf.basic=ALL-UNNAMED \
    ${VM_OPTIONS} \
    game-exec.jar

```