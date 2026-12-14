FROM mcr.microsoft.com/dotnet/runtime-deps:11.0.1-resolute-chiseled@sha256:84a3c075e0dac9556c0f49a46ecc196dba0289e5b29b4b2eb9a655d94495819b AS base
WORKDIR /app

FROM mcr.microsoft.com/dotnet/sdk:11.0.101-resolute-aot@sha256:a0a791b4c4c8256cd3dcb83006c110222cfdd806fbce556604ccf8da02b24bff AS build
WORKDIR /src
COPY ["Directory.Build.props", "."]
COPY ["src/HostsParser/HostsParser.csproj", "."]
RUN dotnet restore "HostsParser.csproj" --locked-mode
COPY ["src/HostsParser", "."]

FROM build AS publish
RUN dotnet publish "HostsParser.csproj" -c Release -o /app/publish /p:UseAppHost=true

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["./HostsParser"]
