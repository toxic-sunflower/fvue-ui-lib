# upstream diff 3.44.0 → 3.57.0

Changed items: 208

> [!WARNING]
> Possible breaking changes:
> - removed exports in index: TablePagination, TablePaginationLayout, TablePaginationProps, TableRowsPerPageSelect, TableRowsPerPageSelectProps
> - removed props in index:CreatorCard: description, actions
> - changed prop types in index:CreatorCard: name
> - removed props in index:CreatorCardProps: description, actions
> - changed prop types in index:CreatorCardProps: name
> - changed prop types in index:DialogContent: size
> - changed prop types in index:DialogContentProps: size
> - removed props in index:DropdownMenuReorderDetail: value, label, from, to, total

## added exports (index): +84
+ BookmarkIcon
+ BookmarkIconProps
+ DialogContentAccent
+ DialogContentSize
+ DialogOverlayVariant
+ DocumentIcon
+ DocumentIconProps
+ EmptyStateTitleAs
+ EpisodesIcon
+ EpisodesIconProps
+ FilterMenu
+ FilterMenuOption
+ FilterMenuProps
+ FilterSheet
+ FilterSheetCheckList
+ FilterSheetCheckListProps
+ FilterSheetProps
+ InlineEmptyState
+ InlineEmptyStateProps
+ MediaPlayChip
+ MediaPlayChipProps
+ MorphPanel
+ MorphPanelProps
+ ParsedTagName
+ Popover
+ PopoverAnchor
+ PopoverAnchorProps
+ PopoverClose
+ PopoverCloseProps
+ PopoverContent
+ PopoverContentBaseProps
+ PopoverContentName
+ PopoverContentProps
+ PopoverProps
+ PopoverTrigger
+ PopoverTriggerProps
+ ReorganiseIcon
+ ReorganiseIconProps
+ SelectSurface
+ ShortsIcon
+ ShortsIconProps
+ SkeletonRadius
+ SpinnerIconProps
+ TableCardPagination
+ TableCardPaginationProps
+ TableMediaTile
+ TableMediaTileProps
+ TableRowButton
+ TableRowButtonProps
+ TableRowLink
+ TableRowLinkProps
+ TableToolbarAction
+ TableToolbarActionProps
+ TableToolbarButton
+ TableToolbarButtonProps
+ TableToolbarSearch
+ TableToolbarSearchFilter
+ TableToolbarSearchFilterOption
+ TableToolbarSearchProps
+ TableTruncatedText
… (+24 more)

## added exports (charts): +2
+ ChartGrid
+ ChartGridProps

## added exports (date-picker): +7
+ DatePickerSize
+ DateRangePanel
+ DateRangePanelProps
+ DateRangePicker
+ DateRangePickerProps
+ DateRangePreset
+ DateRangeValue

## removed exports (index): −5
− TablePagination
− TablePaginationLayout
− TablePaginationProps
− TableRowsPerPageSelect
− TableRowsPerPageSelectProps

## changed props/types: 51
### index:BaseIconProps
+ prop spin
### index:ButtonVariant
### index:Card
+ prop asChild
### index:CardProps
+ prop asChild
### index:CreatorCard
+ prop pill
+ prop verified
+ prop verifiedLabel
+ prop tagline
+ prop content
+ prop action
− prop description
− prop actions
~ prop name: `string` → `React_2.ReactNode`
### index:CreatorCardProps
+ prop pill
+ prop verified
+ prop verifiedLabel
+ prop tagline
+ prop content
+ prop action
− prop description
− prop actions
~ prop name: `string` → `React_2.ReactNode`
### index:DialogContent
+ prop aside
+ prop asideLabel
+ prop accent
+ prop step
~ prop size: `"sm" | "md" | "lg"` → `DialogContentSize`
### index:DialogContentProps
+ prop aside
+ prop asideLabel
+ prop accent
+ prop step
~ prop size: `"sm" | "md" | "lg"` → `DialogContentSize`
### index:DialogHeader
+ prop actions
+ prop description
+ prop graphic
### index:DialogHeaderProps
+ prop actions
+ prop description
+ prop graphic
### index:DialogOverlay
+ prop variant
### index:DialogOverlayProps
+ prop variant
### index:DrawerContent
+ prop step
### index:DrawerContentProps
+ prop step
### index:DrawerHeader
+ prop showBack
+ prop onBack
+ prop backLabel
### index:DrawerHeaderProps
+ prop showBack
+ prop onBack
+ prop backLabel
### index:DrawerVariant
### index:DropdownMenuGroup
### index:DropdownMenuItem
+ prop trailingAction
### index:DropdownMenuItemProps
+ prop trailingAction
### index:DropdownMenuRadioGroup
### index:DropdownMenuReorderDetail
− prop value
− prop label
− prop from
− prop to
− prop total
### index:EmptyState
+ prop titleAs
### index:EmptyStateProps
+ prop titleAs
### index:IconButtonVariant
### index:LinkSize
### index:LinkVariant
### index:SegmentedControlAppearance
### index:Select
+ prop surface
### index:SelectGroup
### index:SelectProps
+ prop surface
### index:Skeleton
+ prop radius
### index:SkeletonProps
+ prop radius
### index:SpinnerIcon
+ prop size
### index:SwitchSize
### index:TableCell
+ prop nowrap
### index:TableCellProps
+ prop nowrap
### index:TableMediaThumbnailSize
### index:TableRow
+ prop interactive
### index:TableRowProps
+ prop interactive
… (+11 more)

## tokens: +54 −0 ~0
+ --color-border-input
+ --color-border-input-hover
+ --color-buttons-secondary-error-content
+ --color-buttons-secondary-error-default
+ --color-buttons-secondary-error-hover
+ --color-buttons-tertiary-error-content
+ --color-buttons-tertiary-error-default
+ --color-buttons-tertiary-error-hover
+ --color-content-always-secondary
+ --color-interaction-pressed
+ --color-menu-item-selected
+ --color-menu-item-selected-hover
+ --color-menu-item-selected-hover-secondary
+ --color-navigation-background
+ --color-navigation-item-hover
+ --color-navigation-item-selected
+ --color-surface-table-row
+ --color-tag-amber-content
+ --color-tag-amber-content-strong
+ --color-tag-amber-surface
+ --color-tag-amber-surface-strong
+ --color-tag-blue-content
+ --color-tag-blue-content-strong
+ --color-tag-blue-surface
+ --color-tag-blue-surface-strong
+ --color-tag-gray-content
+ --color-tag-gray-content-strong
+ --color-tag-gray-surface
+ --color-tag-gray-surface-strong
+ --color-tag-green-content

## icons: +5 −0
+ BookmarkIcon
+ DocumentIcon
+ EpisodesIcon
+ ReorganiseIcon
+ ShortsIcon

