# upstream diff 3.44.0 → 3.55.0

Changed items: 165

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

## added exports (index): +64
+ BookmarkIcon
+ BookmarkIconProps
+ DialogContentSize
+ DocumentIcon
+ DocumentIconProps
+ EmptyStateTitleAs
+ EpisodesIcon
+ EpisodesIconProps
+ FilterMenu
+ FilterMenuOption
+ FilterMenuProps
+ InlineEmptyState
+ InlineEmptyStateProps
+ MediaPlayChip
+ MediaPlayChipProps
+ MorphPanel
+ MorphPanelProps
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
+ TableToolbarSearchProps
+ TableTruncatedText
+ TableTruncatedTextProps
+ TabsListSkeleton
+ TabsListSkeletonProps
+ Tag
+ TagProps
+ TagRemoveVisibility
+ TagSize
+ TagVariant
+ UndoAlertPrompt
… (+4 more)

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

## changed props/types: 44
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
+ prop step
~ prop size: `"sm" | "md" | "lg"` → `DialogContentSize`
### index:DialogContentProps
+ prop step
~ prop size: `"sm" | "md" | "lg"` → `DialogContentSize`
### index:DialogHeader
+ prop description
+ prop graphic
### index:DialogHeaderProps
+ prop description
+ prop graphic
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
### index:SelectGroup
### index:Skeleton
+ prop radius
### index:SkeletonProps
+ prop radius
### index:SpinnerIcon
+ prop size
### index:TableCell
+ prop nowrap
### index:TableCellProps
+ prop nowrap
### index:TableMediaThumbnailSize
### index:TableRow
+ prop interactive
### index:TableRowProps
+ prop interactive
### index:TableSize
### index:TableToolbar
+ prop search
### index:TableToolbarProps
+ prop search
### index:UserItem
+ prop padding
### index:UserItemProps
+ prop padding
… (+4 more)

## tokens: +38 −0 ~0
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
+ --color-tag-amber-surface
+ --color-tag-blue-content
+ --color-tag-blue-surface
+ --color-tag-gray-content
+ --color-tag-gray-surface
+ --color-tag-green-content
+ --color-tag-green-surface
+ --color-tag-hover-overlay
+ --color-tag-pink-content
+ --color-tag-pink-surface
+ --color-tag-purple-content
+ --color-tag-purple-surface

## icons: +5 −0
+ BookmarkIcon
+ DocumentIcon
+ EpisodesIcon
+ ReorganiseIcon
+ ShortsIcon

