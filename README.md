# Ilmversity Widgets Module

A React module providing various widget components for the Ilmversity portal.

## Structure

```
widgets-module/
├── index.ts                    # Main exports
├── package.json                # Module configuration
├── README.md                  # This file
├── WidgetsPage.tsx            # Main routing component
└── components/
    ├── Charts.tsx             # Chart widgets
    ├── Feeds.tsx              # Feed widgets
    ├── Lists.tsx              # List widgets
    ├── Mixed.tsx              # Mixed content widgets
    ├── Statistics.tsx         # Statistics widgets
    └── Tables.tsx             # Table widgets
```

## Usage

### Import in main application:
```typescript
import WidgetsPage from 'app/modules/widgets'
// or
import {WidgetsPage} from 'app/modules/widgets'
```

### Available exports:
- `WidgetsPage` - Main routing component for widget pages
- `Charts` - Chart widget components
- `Feeds` - Feed widget components
- `Lists` - List widget components
- `Mixed` - Mixed content widget components
- `Statistics` - Statistics widget components
- `Tables` - Table widget components

## Features

- **Chart widgets**: ApexCharts and Chart.js integration
- **Data visualization**: Statistics and analytics widgets
- **Content widgets**: Feeds, lists, and mixed content
- **Responsive design**: Works on all screen sizes
- **Modular components**: Easy to customize and extend

## Dependencies

This module depends on:
- React 19.1.0+
- React Router 7.6.0+
- ApexCharts 4.7.0+
- Chart.js 4.4.9+
- _metronic layout core (for PageLink, PageTitle)

## Development

This module is designed to be used as a Git submodule in the main Ilmversity portal project.

## License

MIT 