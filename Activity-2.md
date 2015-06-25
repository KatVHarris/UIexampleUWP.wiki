<h3>Split View</h3>

Split view is UWP's Hamburger menus. There are four styles of menu that you can choose from. Here's how you add it to your code. 

The first part is to add a button that will pull out the menu. 

    `<RelativePanel Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">
            <Button Name="SplitViewButton" Background="Transparent" Padding="0,-6" Margin="12" Click="SplitViewButton_Click">
                <FontIcon FontFamily="{ThemeResource ContentControlThemeFontFamily}" Glyph="&#x2261;" FontSize="32" Margin="0,-8,0,0"/>
            </Button>
            <TextBlock Style="{ThemeResource SubheaderTextBlockStyle}" Text="APP Title Goes Here" 
                   RelativePanel.RightOf="SplitViewButton" />
            </RelativePanel>`    

Next lets add the Split View. In all Split views your menus will exist in a SplitView.Pane xaml object. 

    `<SplitView x:Name="MySplitView" DisplayMode="Inline"  PaneBackground="{ThemeResource ApplicationPageBackgroundThemeBrush}" OpenPaneLength="200"
                   RelativePanel.AlignRightWithPanel="True" RelativePanel.AlignLeftWithPanel="True" RelativePanel.Below="SplitViewButton">
                <SplitView.Pane>
                    <RelativePanel>
                        <!-- Static Relativepanel, substitutes nested stackpanel or grid with rows/columns for this simple scenario -->
                        <AppBarButton x:Name="BackgroundButton" Icon="Pictures"/>
                        <TextBlock Text="Background"  
                               RelativePanel.RightOf="BackgroundButton" />
                        <AppBarButton x:Name="LockButton" Icon="SetLockScreen" 
                                  RelativePanel.Below="BackgroundButton"/>
                        <TextBlock Text="Lock screen"  
                               RelativePanel.RightOf="LockButton" RelativePanel.Below="BackgroundButton"  />
                        <AppBarButton x:Name="CameraButton" Icon="Camera" 
                                  RelativePanel.Below="LockButton" />
                        <TextBlock Text="Camera"  
                               RelativePanel.RightOf="CameraButton" RelativePanel.Below="LockButton" />
                    </RelativePanel>
                </SplitView.Pane>
         </SplitView>`

Now we need to move the Relative Panel we made before with the ScrollViewer into our SplitView so that they can be inline with each other. The code should look like this:

    `</SplitView.Pane>
                <ScrollViewer VerticalScrollBarVisibility="Auto" VerticalScrollMode="Auto" HorizontalScrollBarVisibility="Disabled" HorizontalScrollMode="Disabled">
                    <RelativePanel Margin="50,38,0,0" VerticalAlignment="Top" HorizontalAlignment="Left" Width="300" Grid.Row="1">
                        <Rectangle x:Name="Rectangle1" Fill="Red" Height="100" Width="100"/>
                        <Rectangle x:Name="Rectangle2" Fill="Blue" Height="100" Width="100" RelativePanel.RightOf="Rectangle1" Margin="8,0,0,0"/>
                        <Rectangle x:Name="Rectangle3" Fill="Green" Height="100" Width="100" RelativePanel.Below="Rectangle1" Margin="0,8,0,0"/>
                        <Rectangle x:Name="Rectangle4" Fill="Yellow" Height="100" Width="100" RelativePanel.AlignBottomWithPanel="True" RelativePanel.AlignRightWithPanel="True" Margin="0,8,0,0"/>
                    </RelativePanel>
                </ScrollViewer>
            </SplitView>
         </RelativePanel>`

The visual side of the code is now complete. To have it work we need to add the Button Functionality. In the Main.xaml.cs file add the following to the Class:

     private void SplitViewButton_Click(object sender, RoutedEventArgs e)
        {
            MySplitView.IsPaneOpen = !MySplitView.IsPaneOpen;
        } 