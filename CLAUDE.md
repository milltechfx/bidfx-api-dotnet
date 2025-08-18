# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is the BidFX Public API for .NET, a C# library targeting .NET 8.0 that provides real-time FX pricing and trading capabilities. The API connects to BidFX's trading platform using optimized binary protocols (Pixie for pricing, Puffin for some operations) and REST for trading.

## Build and Development Commands

```bash
# Build the solution
dotnet build API.sln

# Build specific project
dotnet build BidFX.Public.API/BidFX.Public.API.csproj

# Run all tests
dotnet test BidFX.Public.API.Test/BidFX.Public.API.Test.csproj

# Build in Release mode
dotnet build -c Release API.sln

# Run example application
dotnet run --project BidFX.Public.API.Example
```

## Project Structure

- **BidFX.Public.API/**: Main API library (.NET 8.0)
  - `src/Client.cs` & `DefaultClient.cs`: Entry points for API usage
  - `src/Price/`: Real-time pricing functionality with pub-sub model
    - `Plugin/Pixie/`: Binary protocol implementation for pricing streams
    - `Plugin/Puffin/`: Alternative protocol implementation
    - `Subject/`: Subject/subscription management for price feeds
  - `src/Trade/`: Trading functionality via REST API
    - `Order/`: Order builders for FX, Futures orders
    - `Instruction/`: Order amendments and cancellations
    - `Rest/`: REST client and JSON marshalling
  - `src/Tools/`: Utility classes and helpers

- **BidFX.Public.API.Test/**: NUnit test suite (.NET 8.0)
- **BidFX.Public.API.Example/**: Example applications demonstrating API usage

## Architecture

### Core Components

1. **Client**: Main entry point, typically accessed via `DefaultClient.Client` singleton
2. **PriceManager**: Manages real-time price subscriptions via binary protocols
3. **TradeSession**: Handles order submission via REST API
4. **Subject System**: Immutable subject identifiers for price subscriptions built using `SubjectBuilder`

### Key Patterns

- **Event-driven**: Uses .NET event pattern for price updates, status changes, and trade responses
- **Builder Pattern**: Extensive use of builders for orders (`FxOrderBuilder`) and subjects (`SubjectBuilder`)
- **Protocol Abstraction**: Pluggable provider system supporting multiple binary protocols (Pixie, Puffin)

### Essential Classes for Development

- `BidFX.Public.API.DefaultClient`: Singleton access to main client
- `BidFX.Public.API.Price.Subject.SubjectBuilder`: For creating price subscription subjects
- `BidFX.Public.API.Price.Subject.CommonSubjects`: Helper methods for common subject types
- `BidFX.Public.API.Trade.Order.FxOrderBuilder`: For creating FX orders
- `BidFX.Public.API.Price.FieldName`: Constants for price field names

## Testing

Tests use NUnit framework with Moq for mocking. Test structure mirrors the main project organization under `test/` directory.

## Dependencies

- **Serilog**: Logging framework (required)
- **NUnit**: Testing framework
- **Moq**: Mocking framework for tests
- **Castle.Core**: Dependency for Moq

## Release Process

Use `scripts/release.sh` for version management and releases. The script handles version bumping, git tagging, and pushing releases.