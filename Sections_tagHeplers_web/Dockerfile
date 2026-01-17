FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS base
USER $APP_UID
WORKDIR /app
EXPOSE 8080
EXPOSE 8081

FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
ARG BUILD_CONFIGURATION=Release
WORKDIR /src
COPY ["Sections_tagHeplers_web/Sections_tagHeplers_web.csproj", "Sections_tagHeplers_web/"]
RUN dotnet restore "Sections_tagHeplers_web/Sections_tagHeplers_web.csproj"
COPY . .
WORKDIR "/src/Sections_tagHeplers_web"
RUN dotnet build "./Sections_tagHeplers_web.csproj" -c $BUILD_CONFIGURATION -o /app/build

FROM build AS publish
ARG BUILD_CONFIGURATION=Release
RUN dotnet publish "./Sections_tagHeplers_web.csproj" -c $BUILD_CONFIGURATION -o /app/publish /p:UseAppHost=false

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "Sections_tagHeplers_web.dll"]
