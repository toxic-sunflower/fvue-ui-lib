# upstream diff 3.44.0 → 3.60.0

Changed items: 337

> [!WARNING]
> Possible breaking changes:
> - removed exports in index: TablePagination, TablePaginationLayout, TablePaginationProps, TableRowsPerPageSelect, TableRowsPerPageSelectProps
> - removed props in index:CreatorCard: description, actions
> - changed prop types in index:CreatorCard: name
> - removed props in index:CreatorCardProps: description, actions
> - changed prop types in index:CreatorCardProps: name
> - changed prop types in index:DialogContent: size, mobilePresentation
> - changed prop types in index:DialogContentProps: size, mobilePresentation
> - removed props in index:DropdownMenuReorderDetail: value, label, from, to, total

## added exports (index): +162
+ ArchiveIcon
+ ArchiveIconProps
+ ArrowDiagonalBottomIcon
+ ArrowDiagonalBottomIconProps
+ ArrowLinkIcon
+ ArrowLinkIconProps
+ ArrowSortDownIcon
+ ArrowSortDownIconProps
+ ArrowSortUpIcon
+ ArrowSortUpIconProps
+ AudioMuteIcon
+ AudioMuteIconProps
+ AudioUpIcon
+ AudioUpIconProps
+ BookmarkIcon
+ BookmarkIconProps
+ CheckoutLinkIcon
+ CheckoutLinkIconProps
+ CloseCircleIcon
+ CloseCircleIconProps
+ Copy2Icon
+ Copy2IconProps
+ DesktopIcon
+ DesktopIconProps
+ DialogContentAccent
+ DialogContentSize
+ DialogOverlayVariant
+ DividerVariant
+ DocumentIcon
+ DocumentIconProps
+ DragIcon
+ DragIconProps
+ EmptyStateTitleAs
+ EpisodesIcon
+ EpisodesIconProps
+ FavouriteButton
+ FavouriteButtonProps
+ FavouriteButtonSize
+ FilterMenu
+ FilterMenuOption
+ FilterMenuProps
+ FilterSheet
+ FilterSheetCheckList
+ FilterSheetCheckListProps
+ FilterSheetProps
+ FingerPrintIcon
+ FingerPrintIconProps
+ Gif2Icon
+ Gif2IconProps
+ GoogleColorIcon
+ Grid4Icon
+ Grid4IconProps
+ Grid9Icon
+ Grid9IconProps
+ GridListIcon
+ GridListIconProps
+ IconArtwork
+ IconArtworkProvider
+ IconArtworkProviderProps
+ ImageChoiceTile
… (+102 more)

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

## changed props/types: 70
### index:BaseIconProps
+ prop spin
### index:ButtonVariant
### index:Card
+ prop asChild
### index:CardHierarchy
### index:CardProps
+ prop asChild
### index:ChatMessage
+ prop thinkingLabel
### index:ChatMessageProps
+ prop thinkingLabel
### index:ChatMessageVariant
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
+ prop asideFallback
+ prop accent
+ prop step
~ prop size: `"sm" | "md" | "lg"` → `DialogContentSize`
~ prop mobilePresentation: `"sheet" | "card"` → `DialogMobilePresentation`
### index:DialogContentProps
+ prop aside
+ prop asideLabel
+ prop asideFallback
+ prop accent
+ prop step
~ prop size: `"sm" | "md" | "lg"` → `DialogContentSize`
~ prop mobilePresentation: `"sheet" | "card"` → `DialogMobilePresentation`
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
### index:Divider
+ prop variant
### index:DividerProps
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
### index:IconPath
+ prop ko
+ prop clip
+ prop op
### index:InfoBoxContent
+ prop size
+ prop status
+ prop onClose
+ prop closeLabel
### index:InfoBoxContentProps
+ prop size
+ prop status
+ prop onClose
+ prop closeLabel
### index:LinkSize
### index:LinkVariant
### index:ProgressBarItemSize
### index:ProgressBarItemVariant
### index:Radio
+ prop variant
+ prop icon
### index:RadioProps
+ prop variant
+ prop icon
… (+30 more)

## tokens: +55 −0 ~0
+ --color-border-input
+ --color-border-input-hover
+ --color-border-strong-inverted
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

## icons: +36 −0
+ ArchiveIcon
+ ArrowDiagonalBottomIcon
+ ArrowLinkIcon
+ ArrowSortDownIcon
+ ArrowSortUpIcon
+ AudioMuteIcon
+ AudioUpIcon
+ BookmarkIcon
+ CheckoutLinkIcon
+ CloseCircleIcon
+ Copy2Icon
+ DesktopIcon
+ DocumentIcon
+ DragIcon
+ EpisodesIcon
+ FingerPrintIcon
+ Gif2Icon
+ GoogleColorIcon
+ Grid4Icon
+ Grid9Icon
+ GridListIcon
+ MobileIcon
+ PercentageSquareIcon
+ Phone2Icon
+ PositionIcon
+ ReduceIcon
+ ReorganiseIcon
+ ReverseLeftIcon
+ ReverseRightIcon
+ Settings2Icon
+ ShieldOnIcon
+ ShortsIcon
+ SortIcon
+ StarSlashIcon
+ SwapIcon
+ XIcon

