# syntax=docker/dockerfile:1

# --- Étape 1 : build & publish ---
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src

COPY Indotalent.sln ./
COPY Core/Application/Application.csproj Core/Application/
COPY Core/Domain/Domain.csproj Core/Domain/
COPY Infrastructure/Infrastructure/Infrastructure.csproj Infrastructure/Infrastructure/
COPY Presentation/ASPNET/ASPNET.csproj Presentation/ASPNET/
RUN dotnet restore Presentation/ASPNET/ASPNET.csproj

COPY Core/Application/ Core/Application/
COPY Core/Domain/ Core/Domain/
COPY Infrastructure/Infrastructure/ Infrastructure/Infrastructure/
COPY Presentation/ASPNET/ Presentation/ASPNET/

RUN dotnet publish Presentation/ASPNET/ASPNET.csproj -c Release -o /app/publish --no-restore

# --- Étape 2 : image d'exécution ---
FROM mcr.microsoft.com/dotnet/aspnet:9.0 AS runtime
WORKDIR /app

# Dossiers persistants (logs, images, documents uploadés) — à monter en volume
RUN mkdir -p wwwroot/app_data/logs wwwroot/app_data/images wwwroot/app_data/docs

COPY --from=build /app/publish .

EXPOSE 8080
ENV ASPNETCORE_ENVIRONMENT=Production

ENTRYPOINT ["dotnet", "ASPNET.dll"]
