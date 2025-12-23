# 1. Сборка (используем официальный образ .NET 10 SDK)
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src

# 2. Копируем файл проекта из подпапки
COPY ["IntegrationPlatform/IntegrationPlatform.csproj", "IntegrationPlatform/"]
RUN dotnet restore "IntegrationPlatform/IntegrationPlatform.csproj"

# 3. Копируем все файлы и собираем проект
COPY . .
WORKDIR "/src/IntegrationPlatform"
RUN dotnet build "IntegrationPlatform.csproj" -c Release -o /app/build

# 4. Публикация
FROM build AS publish
RUN dotnet publish "IntegrationPlatform.csproj" -c Release -o /app/publish /p:UseAppHost=false

# 5. Финальный образ для запуска
FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
COPY --from=publish /app/publish .

# Railway требует, чтобы приложение слушало порт, который он даст в переменной PORT
ENV ASPNETCORE_URLS=http://+:80
# Замени на имя своего dll, если оно отличается
ENTRYPOINT ["dotnet", "IntegrationPlatform.dll"]