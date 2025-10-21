# Base stage - runtime environment
FROM mcr.microsoft.com/dotnet/aspnet:10.0-preview AS base
USER app
WORKDIR /app
EXPOSE 8080
EXPOSE 8081

# Build stage - SDK environment for building
FROM mcr.microsoft.com/dotnet/sdk:10.0-preview AS build
ARG BUILD_CONFIGURATION=Release
WORKDIR /src

# Copy solution-level configuration files
COPY ["Directory.Build.props", "./"]
COPY ["Directory.Packages.props", "./"]
COPY ["nuget.config", "./"]

# Copy project files for restore
COPY ["src/WebApp/WebApp.csproj", "src/WebApp/"]
COPY ["src/eShop.ServiceDefaults/eShop.ServiceDefaults.csproj", "src/eShop.ServiceDefaults/"]
COPY ["src/EventBusRabbitMQ/EventBusRabbitMQ.csproj", "src/EventBusRabbitMQ/"]
COPY ["src/WebAppComponents/WebAppComponents.csproj", "src/WebAppComponents/"]
COPY ["src/EventBus/EventBus.csproj", "src/EventBus/"]

# Restore dependencies
RUN dotnet restore "src/WebApp/WebApp.csproj"

# Copy source code and Proto files
COPY ["src/WebApp/", "src/WebApp/"]
COPY ["src/eShop.ServiceDefaults/", "src/eShop.ServiceDefaults/"]
COPY ["src/EventBusRabbitMQ/", "src/EventBusRabbitMQ/"]
COPY ["src/WebAppComponents/", "src/WebAppComponents/"]
COPY ["src/EventBus/", "src/EventBus/"]
COPY ["src/Basket.API/Proto/", "src/Basket.API/Proto/"]
COPY ["src/Shared/", "src/Shared/"]

# Build the project
WORKDIR /src/src/WebApp
RUN dotnet build "WebApp.csproj" -c $BUILD_CONFIGURATION -o /app/build

# Publish stage - create optimized output
FROM build AS publish
ARG BUILD_CONFIGURATION=Release
RUN dotnet publish "WebApp.csproj" -c $BUILD_CONFIGURATION -o /app/publish /p:UseAppHost=false

# Final stage - runtime image
FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "WebApp.dll"]
