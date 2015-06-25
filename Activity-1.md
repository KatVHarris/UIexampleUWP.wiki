<h2>Activity 1 - Realtive Panel</h2>
First add a Relative Panel to your Grid.  
     `<RelativePanel Width="300" Margin="0,100,0,0" VerticalAlignment="Top"></RelativePanel>`     


Then Lets add some content to this panel that will be relative to our initial or anchor object, aka Square 1.   

    `<Rectangle x:Name="Square1" Fill="Red" Height="50" Width="50"/>`

The following squares will now be placed in the Panel relative to that initial Square.    

    <Rectangle x:Name="Square2" Fill="Blue" Height="50" Width="50" RelativePanel.RightOf="Rectangle1" Margin="8,0,0,0"/>
     <Rectangle x:Name="Square3" Fill="Green" Height="50" Width="50" RelativePanel.AlignRightWithPanel="True"/>
     <Rectangle x:Name="Square4" Fill="Yellow" Height="50" Width="50" RelativePanel.Below="Rectangle3" RelativePanel.AlignHorizontalCenterWith="Rectangle3" Margin="0,8,0,0"/>         


Cool. Let's make sure that we can still view everything though when the width changes. We can do this with adaptive triggers, but for now let's add a scroller.

    `            <ScrollViewer VerticalScrollBarVisibility="Auto" VerticalScrollMode="Auto" HorizontalScrollBarVisibility="Disabled" HorizontalScrollMode="Disabled"></scrollViewer>


