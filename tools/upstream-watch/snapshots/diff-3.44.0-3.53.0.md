# upstream diff 3.44.0 → 3.53.0

Changed items: 136

> [!WARNING]
> Possible breaking changes:
> - removed exports in index: TablePagination, TablePaginationLayout, TablePaginationProps, TableRowsPerPageSelect, TableRowsPerPageSelectProps
> - removed props in index:CreatorCard: description, actions
> - changed prop types in index:CreatorCard: name
> - removed props in index:CreatorCardProps: description, actions
> - changed prop types in index:CreatorCardProps: name
> - changed prop types in index:DialogContent: size
> - changed prop types in index:DialogContentProps: size

## added exports (index): +56
+ BookmarkIcon
+ BookmarkIconProps
+ DialogContentSize
+ DocumentIcon
+ DocumentIconProps
+ EmptyStateTitleAs
+ EpisodesIcon
+ EpisodesIconProps
+ InlineEmptyState
+ InlineEmptyStateProps
+ MediaPlayChip
+ MediaPlayChipProps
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
+ UndoAlertPromptProps
+ UndoAlertPromptType
+ UserItemPadding
+ formatPlayChipDuration

## added exports (charts): +2
+ ChartGrid
+ ChartGridProps

## added exports (date-picker): +1
+ DatePickerSize

## removed exports (index): −5
− TablePagination
− TablePaginationLayout
− TablePaginationProps
− TableRowsPerPageSelect
− TableRowsPerPageSelectProps

## changed props/types: 36
### index:BaseIconProps
+ prop spin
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
~ prop size: `"sm" | "md" | "lg"` → `DialogContentSize`
### index:DialogContentProps
~ prop size: `"sm" | "md" | "lg"` → `DialogContentSize`
### index:DrawerVariant
### index:DropdownMenuGroup
### index:DropdownMenuItem
+ prop trailingAction
### index:DropdownMenuItemProps
+ prop trailingAction
### index:DropdownMenuRadioGroup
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
### charts:ChartCard
+ prop fullHeight
### charts:ChartCardProps
+ prop fullHeight
### date-picker:DatePickerOwnProps
+ prop size
### animated-icons:AnimatedIconProps
+ prop spin

## tokens: +32 −0 ~0
+ --color-border-input
+ --color-border-input-hover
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
+ --color-tag-red-content
+ --color-tag-red-surface
+ --color-tag-selected-overlay
+ --color-tag-teal-content
+ --color-tag-teal-surface
+ --typography-body-default-16px-regular-font-weight

## icons: +4 −0
+ BookmarkIcon
+ DocumentIcon
+ EpisodesIcon
+ ShortsIcon

