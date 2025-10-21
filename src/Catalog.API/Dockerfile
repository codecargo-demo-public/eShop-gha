# Base stage
FROM mcr.microsoft.com/dotnet/aspnet:10.0-preview AS base
WORKDIR /app
EXPOSE 8080
EXPOSE 8081

# Build stage
FROM mcr.microsoft.com/dotnet/sdk:10.0-preview AS build
ARG BUILD_CONFIGURATION=Release
WORKDIR /src

# Copy solution-level configuration files
COPY ["Directory.Build.props", "."]
COPY ["Directory.Packages.props", "."]
COPY ["nuget.config", "."]

# Copy shared files
COPY ["src/Shared/ActivityExtensions.cs", "src/Shared/"]
COPY ["src/Shared/MigrateDbContextExtensions.cs", "src/Shared/"]

# Copy project files for restore
COPY ["src/Catalog.API/Catalog.API.csproj", "src/Catalog.API/"]
COPY ["src/eShop.ServiceDefaults/eShop.ServiceDefaults.csproj", "src/eShop.ServiceDefaults/"]
COPY ["src/EventBusRabbitMQ/EventBusRabbitMQ.csproj", "src/EventBusRabbitMQ/"]
COPY ["src/IntegrationEventLogEF/IntegrationEventLogEF.csproj", "src/IntegrationEventLogEF/"]
COPY ["src/EventBus/EventBus.csproj", "src/EventBus/"]

# Restore dependencies
RUN dotnet restore "src/Catalog.API/Catalog.API.csproj"

# Copy all source code
COPY ["src/Catalog.API/", "src/Catalog.API/"]
COPY ["src/eShop.ServiceDefaults/", "src/eShop.ServiceDefaults/"]
COPY ["src/EventBusRabbitMQ/", "src/EventBusRabbitMQ/"]
COPY ["src/IntegrationEventLogEF/", "src/IntegrationEventLogEF/"]
COPY ["src/EventBus/", "src/EventBus/"]

WORKDIR "/src/src/Catalog.API"

# Publish stage
FROM build AS publish
ARG BUILD_CONFIGURATION=Release
# Skip OpenAPI document generation during publish (causes version mismatch issues in Docker)
# Using OpenApiGenerateDocuments=false to disable the GenerateOpenApiDocuments MSBuild target
RUN dotnet publish "Catalog.API.csproj" -c $BUILD_CONFIGURATION -o /app/publish /p:UseAppHost=false /p:OpenApiGenerateDocuments=false

# Final stage
FROM base AS final
WORKDIR /app
USER app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "Catalog.API.dll"]
