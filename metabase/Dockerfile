FROM eclipse-temurin:19-jre

ENV MB_PLUGINS_DIR=/plugins/

ADD https://downloads.metabase.com/v0.52.13/metabase.jar /home
ADD https://github.com/MotherDuck-Open-Source/metabase_duckdb_driver/releases/download/0.2.12-b/duckdb.metabase-driver.jar /plugins/

RUN chmod 744 /plugins/duckdb.metabase-driver.jar

EXPOSE 3000

CMD ["java", "-jar", "/home/metabase.jar"]