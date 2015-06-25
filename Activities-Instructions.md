<h2>Activity 1 - Realtive Panel</h2>
First add a Relative Panel to your Grid.  
     `<RelativePanel Width="300" Margin="0,100,0,0" VerticalAlignment="Top"></RelativePanel>`     


Then Lets add some content to this panel that will be relative to our initial or anchor object, aka Square 1.   

    `       <Rectangle x:Name="Rectangle1" Fill="Red" Height="50" Width="50"/>
            <Rectangle x:Name="Rectangle2" Fill="Blue" Height="50" Width="50" RelativePanel.RightOf="Rectangle1" Margin="8,0,0,0"/>
            <Rectangle x:Name="Rectangle3" Fill="Green" Height="50" Width="50" RelativePanel.AlignRightWithPanel="True"/>
            <Rectangle x:Name="Rectangle4" Fill="Yellow" Height="50" Width="50" RelativePanel.Below="Rectangle3" RelativePanel.AlignHorizontalCenterWith="Rectangle3" Margin="0,8,0,0"/>`    

Cool. 
